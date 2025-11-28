# Phân Tích Performance Function api.get_stock_availability()

## Tóm Tắt Chức Năng
Function này lấy thông tin tồn kho (availability) của các dịch vụ dựa trên nhiều điều kiện lọc: ngày, reseller, khu vực, loại dịch vụ, và tính riêng tư. Nó kết hợp dữ liệu capacity từ seasons và exceptions với dữ liệu sử dụng thực tế để tính availability.

---

## 🔴 CÁC VẤN ĐỀ PERFORMANCE NGHIÊM TRỌNG

### 1. **CROSS JOIN Tạo Ra Cartesian Product** - ẢNH HƯỞNG CAO ⚠️

**Vị trí:**
```sql
summary AS (
    SELECT ...
    FROM target_services svc
    CROSS JOIN all_time_slices ts
    LEFT JOIN final_capacity fc ...
)
```

**Vấn đề:**
- Nếu có 100 services và 20 time slices → tạo ra 2,000 rows
- Sau đó LEFT JOIN với final_capacity có thể có nhiều NULL
- MIN(fc.available) phải xử lý rất nhiều giá trị NULL
- Càng nhiều service/time slice thì càng chậm theo cấp số nhân

**Giải pháp:**
- Thay CROSS JOIN bằng INNER JOIN với final_capacity trước
- Chỉ tạo các combination có capacity data thực sự
- Chỉ thêm time slices với NULL capacity nếu cần thiết để hiển thị

**Độ cải thiện ước tính: 20-30%**

---

### 2. **Recursive CTE** - ẢNH HƯỞNG CAO ⚠️

**Vị trí:**
```sql
scope_family AS (
    WITH RECURSIVE sf AS (
        SELECT ... FROM svc_scopes cs
        JOIN cap.capacity_scopes s2 ON s2.id = cs.scope_id
        UNION ALL
        SELECT ... FROM sf
        JOIN cap.capacity_scopes p ON p.id = sf.parent_id
    )
    SELECT DISTINCT ...
)
```

**Vấn đề:**
- Recursive traversal cho mỗi service
- Không có giới hạn độ sâu → có thể chạy mãi với hierarchy sâu
- DISTINCT ở cuối phải xử lý tất cả duplicates
- Chạy lại mỗi lần gọi function

**Giải pháp:**
1. **Giải pháp nhanh:** Thêm giới hạn độ sâu
   ```sql
   SELECT ..., 1 AS depth
   ...
   WHERE sf.depth < 50
   ```

2. **Giải pháp tốt nhất:** Tạo bảng cache cho scope hierarchy
   - Tạo table `cap.scope_hierarchy_cache`
   - Pre-calculate tất cả scope relationships
   - Refresh khi có thay đổi scope structure
   - Query chỉ cần SELECT từ cache table → cực nhanh

**Độ cải thiện ước tính: 10-20% (với depth limit), 30-40% (với cache table)**

---

### 3. **Quá Nhiều DISTINCT Operations** - ẢNH HƯỞNG VỪA PHẢI ⚠️

**Vị trí:**
```sql
target_services AS (SELECT DISTINCT ...)
all_time_slices AS (SELECT DISTINCT ...)
svc_scopes AS (SELECT DISTINCT ...)
```

**Vấn đề:**
- DISTINCT yêu cầu sorting/hashing → tốn CPU và memory
- Thường dùng khi JOIN tạo ra duplicates
- Có thể là dấu hiệu của vấn đề về schema hoặc JOIN conditions

**Giải pháp:**
- Kiểm tra xem DISTINCT có thực sự cần thiết không ở mỗi CTE
- Sửa JOIN conditions gây ra duplicates
- Dùng GROUP BY với aggregates khi phù hợp
- Kiểm tra xem `view_reseller_services_distinct` đã xử lý deduplication chưa

**Độ cải thiện ước tính: 5-10%**

---

### 4. **Subquery Trong WHERE Clause** - ẢNH HƯỞNG VỪA PHẢI ⚠️

**Vị trí:**
```sql
used_cap AS (
    SELECT ...
    WHERE ss2.service_id IN (SELECT service_id FROM target_services)
      AND COALESCE(j.override_job_date, j.job_date)::date = p_date
      AND j.status NOT IN (300, 400)
)
```

**Vấn đề:**
- `IN (subquery)` kém hiệu quả hơn JOIN
- `COALESCE` trong WHERE ngăn index được sử dụng trên job_date
- Type casting `::date` cho mỗi row

**Giải pháp:**
1. Thay `IN (subquery)` bằng `INNER JOIN` với target_services
2. Tạo computed column cho effective_job_date và index nó
3. Hoặc tạo functional index:
   ```sql
   CREATE INDEX idx_jobs_effective_date 
   ON public.jobs (offered_slice_id, (COALESCE(override_job_date, job_date)::date), status)
   WHERE status NOT IN (300, 400);
   ```

**Độ cải thiện ước tính: 10-15%**

---

### 5. **ILIKE Pattern Matching** - ẢNH HƯỞNG THẤP-VỪA PHẢI ⚠️

**Vị trí:**
```sql
CASE 
    WHEN s.name ILIKE 'Altour%' THEN 'Altour'
    WHEN s.name ILIKE 'Custom%' THEN 'Custom'
    ELSE s.name
END AS service_name
```

**Vấn đề:**
- ILIKE không phân biệt hoa thường → chậm hơn LIKE
- Không thể dùng regular indexes
- Chạy cho mỗi service row

**Giải pháp:**
1. Dùng LIKE thay vì ILIKE nếu data luôn có case nhất quán
2. Dùng regex một lần: `s.name ~* '^(Altour|Custom)'`
3. Tạo expression index nếu cần thiết
4. **Tốt nhất:** Thêm column `service_category` vào table

**Độ cải thiện ước tính: 2-5%**

---

### 6. **FULL JOIN** - ẢNH HƯỞNG VỪA PHẢI ⚠️

**Vị trí:**
```sql
effective_cap AS (
    SELECT 
        COALESCE(ec.service_id, sc.service_id) AS service_id,
        COALESCE(ec.time_slice_id, sc.time_slice_id) AS time_slice_id,
        COALESCE(ec.exception_capacity, sc.capacity, 0) AS capacity
    FROM season_cap sc
    FULL JOIN exception_cap ec ...
)
```

**Vấn đề:**
- FULL JOIN rất tốn kém (kết hợp LEFT + RIGHT JOIN)
- Nhiều COALESCE operations
- Có thể tạo nhiều NULL-padded rows

**Giải pháp - Dùng UNION ALL:**
```sql
effective_cap AS (
    -- Exception overrides season
    SELECT service_id, time_slice_id, exception_capacity AS capacity
    FROM exception_cap
    
    UNION ALL
    
    -- Season where no exception
    SELECT service_id, time_slice_id, capacity
    FROM season_cap sc
    WHERE NOT EXISTS (
        SELECT 1 FROM exception_cap ec 
        WHERE ec.service_id = sc.service_id 
        AND ec.time_slice_id = sc.time_slice_id
    )
)
```

**Độ cải thiện ước tính: 5-10%**

---

### 7. **Extract Date Mỗi Row** - ẢNH HƯỞNG THẤP ⚠️

**Vị trí:**
```sql
WHERE css.weekday = EXTRACT(DOW FROM p_date)::smallint
```

**Giải pháp:**
```sql
DECLARE
    p_weekday smallint;
BEGIN
    p_weekday := EXTRACT(DOW FROM p_date)::smallint;
    ...
    WHERE css.weekday = p_weekday
```

**Độ cải thiện ước tính: 1-2%**

---

## 📊 THIẾU INDEXES - ẢNH HƯỞNG CỰC CAO ⚠️⚠️⚠️

### **Indexes Cực Kỳ Quan Trọng Cần Tạo Ngay:**

```sql
-- 1. Jobs table - CỰC KỲ QUAN TRỌNG
CREATE INDEX idx_jobs_effective_date_status 
    ON public.jobs (offered_slice_id, (COALESCE(override_job_date, job_date)::date), status)
    WHERE status NOT IN (300, 400);

-- Nếu functional index không support, dùng 2 indexes này:
CREATE INDEX idx_jobs_date_status 
    ON public.jobs (offered_slice_id, job_date, status)
    WHERE status NOT IN (300, 400);

CREATE INDEX idx_jobs_override_date_status 
    ON public.jobs (offered_slice_id, override_job_date, status)
    WHERE override_job_date IS NOT NULL AND status NOT IN (300, 400);

-- 2. Seasons
CREATE INDEX idx_seasons_date_range 
    ON cap.seasons (starts_on, ends_on);

CREATE INDEX idx_scope_season_slices_weekday 
    ON cap.scope_season_slices (scope_season_id, weekday, slice_id);

-- 3. Exceptions
CREATE INDEX idx_exceptions_date_range 
    ON cap.exceptions (starts_on, ends_on);

-- 4. Scope hierarchy (cho recursive CTE)
CREATE INDEX idx_capacity_scopes_parent 
    ON cap.capacity_scopes (parent_id, id);

CREATE INDEX idx_scope_services_service 
    ON cap.scope_services (service_id, scope_id);

-- 5. Time slices
CREATE INDEX idx_time_slices_tenant 
    ON cap.time_slices (tenant_id, starts_at);
```

**Độ cải thiện ước tính từ indexes: 40-50%** 🚀

---

## 📋 THỨ TỰ ƯU TIÊN OPTIMIZE

### ✅ Phase 1: Quick Wins (1-2 giờ)
1. **Tạo indexes** - ẢNH HƯỞNG CỰC CAO
   - Đặc biệt là index trên jobs table
   - Có thể làm ngay không cần sửa code
   
2. **Extract `EXTRACT(DOW FROM p_date)` ra biến** - Dễ làm
   
3. **Thay `IN (subquery)` bằng JOIN** trong used_cap - Dễ làm

4. **Đổi ILIKE thành regex** hoặc LIKE - Dễ làm

**Tổng cải thiện Phase 1: 45-60%** ✅

---

### ✅ Phase 2: Structural Changes (1-2 ngày)
5. **Optimize CROSS JOIN** trong summary CTE
   - Thay bằng INNER JOIN với final_capacity
   
6. **Thay FULL JOIN bằng UNION ALL** trong effective_cap

7. **Xóa các DISTINCT không cần thiết**

8. **Thêm CTE materialization hints** (PostgreSQL 12+)
   ```sql
   scope_family AS MATERIALIZED (...)
   target_services AS NOT MATERIALIZED (...)
   ```

**Tổng cải thiện Phase 2: 65-75%** ✅

---

### ✅ Phase 3: Architectural Changes (1 tuần)
9. **Pre-materialize scope hierarchies** - ẢNH HƯỞNG CAO
   - Tạo table `cap.scope_hierarchy_cache`
   - Refresh khi scope structure thay đổi
   
10. **Thêm computed column** cho effective_job_date

11. **Partition jobs table** theo date (nếu table rất lớn)

12. **Cache service availability** cho các queries thường xuyên

**Tổng cải thiện Phase 3: 75-85%** ✅

---

## 📈 ƯỚC TÍNH CẢI THIỆN PERFORMANCE

### Với Tất Cả Optimizations:
- **Cải thiện dự kiến: 70-85% giảm thời gian thực thi**

### Breakdown:
- **Indexes (Phase 1)**: 40-50% cải thiện 🚀
- **CROSS JOIN optimization (Phase 2)**: +20-30% 🚀
- **Recursive CTE caching (Phase 3)**: +10-20% 🚀  
- **Optimizations khác**: +5-10%

### Ví Dụ:
- **Trước optimize:** 5000ms (5 giây)
- **Sau Phase 1 (indexes):** ~2500ms (2.5 giây) ✅
- **Sau Phase 2:** ~1500ms (1.5 giây) ✅
- **Sau Phase 3:** ~750-1000ms (dưới 1 giây) ✅✅

---

## 🔍 MONITORING & TESTING

### Đo Baseline Performance:
```sql
EXPLAIN (ANALYZE, BUFFERS, VERBOSE, TIMING) 
SELECT api.get_stock_availability('{
    "date": "2025-12-25",
    "reseller_id": 1,
    "is_private": true,
    "area_id": 2,
    "service_type_id": 1
}'::json);
```

### Kiểm Tra Index Usage:
```sql
-- Xem tables nào bị sequential scan nhiều
SELECT 
    schemaname, 
    tablename, 
    seq_scan, 
    seq_tup_read,
    idx_scan,
    seq_tup_read / NULLIF(seq_scan, 0) AS avg_seq_read
FROM pg_stat_user_tables 
WHERE seq_scan > 1000
ORDER BY seq_scan DESC;

-- Xem indexes nào không được dùng
SELECT 
    schemaname, 
    tablename, 
    indexname, 
    idx_scan
FROM pg_stat_user_indexes 
WHERE idx_scan < 100
ORDER BY idx_scan;
```

---

## 💡 KHUYẾN NGHỊ

### Làm Ngay (Ưu Tiên Cao):
1. ✅ **Tạo indexes** (nhất là jobs table) - 40-50% cải thiện
2. ✅ **Thay IN (subquery) bằng JOIN** - 10-15% cải thiện
3. ✅ **Extract weekday ra biến** - 1-2% cải thiện

### Làm Sau (Ưu Tiên Trung Bình):
4. ✅ **Optimize CROSS JOIN** - 20-30% cải thiện thêm
5. ✅ **Thay FULL JOIN bằng UNION ALL** - 5-10% cải thiện thêm

### Làm Khi Có Thời Gian (Long-term):
6. ✅ **Pre-materialize scope hierarchy** - 10-20% cải thiện thêm
7. ✅ **Add computed columns với indexes**
8. ✅ **Implement caching layer**

---

## 📁 FILE ĐÍNH KÈM

1. **performance-analysis.md** - Phân tích chi tiết bằng tiếng Anh
2. **optimized-function.sql** - Function đã được optimize với comments
3. **TOM-TAT-TIENG-VIET.md** - File này

---

## ⚠️ LƯU Ý QUAN TRỌNG

1. **Luôn test trên staging environment trước**
2. **Đo baseline performance trước khi optimize**
3. **Tạo backup trước khi thay đổi function**
4. **Monitor performance sau mỗi thay đổi**
5. **Indexes cần space - kiểm tra disk space trước khi tạo**
6. **Recursive CTE cache table cần refresh mechanism**

---

## 🎯 KẾT LUẬN

Function này có nhiều chỗ có thể optimize, nhưng **3 cải thiện quan trọng nhất là:**

1. **🚀 INDEXES** - Tạo ngay, ảnh hưởng lớn nhất (40-50%)
2. **🚀 CROSS JOIN** - Optimization này rất quan trọng (20-30%)  
3. **🚀 RECURSIVE CTE** - Cache lại sẽ cải thiện đáng kể (10-20%)

Với chỉ **Phase 1 (indexes + một vài sửa đổi nhỏ)**, có thể đạt **~60% cải thiện performance** trong vòng 1-2 giờ! ✅

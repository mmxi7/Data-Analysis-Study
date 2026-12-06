# OUTER JOIN

### OUTER JOIN이란?
두 테이블을 JOIN할 때, **기준 테이블의 모든 행을 결과에 포함**

### 종류
- LEFT OUTER JOIN
- RIGHT OUTER JOIN
- FULL OUTER JOIN (성능에 불리, 거의 사용하지 않음)

### 구문
```sql
SELECT ...
FROM ...
LEFT/RIGHT JOIN ... ON ...
```

# UNION
두 개 이상의 SELECT 결과를 수직으로 합쳐 하나의 결과로 만듦  
중복된 행은 자동으로 제거됨
- 성능에 불리하므로 사용하지 않음

---

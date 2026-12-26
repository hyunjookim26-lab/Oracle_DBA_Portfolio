# 4,500만 건 조회 SQL 튜닝: 암시적 형변환 제거와 Index Skip Scan

> 부트캠프 3인 팀 발표 「복합 컬럼 인덱스와 Index Skip Scan」 중 제가 발표를 맡은 튜닝 사례입니다.
> 현업 사례를 재현한 실습이며, 아래 SQL은 인라인 뷰 부분만 발췌했습니다.

**제가 한 일:** 튜닝 사례 파트 발표를 맡아, SQL Monitoring으로 튜닝 전 SQL의 병목을 확인하고, SQL을 튜닝한 뒤 Orange Trace로 전후 성능을 비교했습니다.

## 결과 요약
| 항목 | 튜닝 전 | 튜닝 후 |
|---|---|---|
| 수행 시간 (Elapsed) | 14.404초 | 0.002초 |
| CPU 시간 | 13.326초 | 0.000초 |
| 논리 읽기 (Query) | 3,000,050 | 155 |
| 디스크 읽기 (Disk) | 3,000,016 | 0 |
| 결과 건수 | 3 | 3 |

인덱스를 추가하지 않고 SQL만 수정했습니다.

## 상황
발주번호 하나로 품목별 QC 검사 결과(합격·불량 집계)를 조회합니다.

- QC 결과 테이블: 4,500만 건 (약 11GB)
- 발주번호 `balju_no`: `VARCHAR2(12)`
- 사용할 인덱스: `(qc_gb_code, balju_no, item_code)`
- `balju_no`가 선두 컬럼인 인덱스는 없음
- 선두 컬럼 `qc_gb_code`의 값은 5종류

## 원인
**1. 문자 컬럼을 숫자와 비교**

```sql
WHERE m.balju_no = 200606050137
```

Oracle이 `TO_NUMBER(m.balju_no)`로 바꿔 비교하므로, 인덱스에서 발주번호 위치를 찾지 못했습니다.

**2. 큰 테이블을 두 번 Full Scan**

합격 집계와 불량 집계 인라인 뷰가 각각 테이블 전체를 읽었습니다.

## 조치
두 인라인 뷰에 똑같이 적용했습니다.

```sql
SELECT /*+ INDEX_SS(m IDX_QC_RESULT_03) */
       m.item_code, m.unit_code, COUNT(*) AS qc_cnt,
       SUM(m.prepare_qty), SUM(m.success_qty)
  FROM tqc_postitem_result m
 WHERE m.balju_no = '200606050137'
 GROUP BY m.item_code, m.unit_code;
```

- 비교값을 문자로 바꿔 암시적 형변환 제거
- 선두 컬럼 값 5종류를 나눠 탐색하는 Index Skip Scan 유도

## 배운 점
- 대기 이벤트만 보면 안 됩니다. 튜닝 전 `direct path read` 대기는 0.113초였고, 시간 대부분은 CPU였습니다.
- Skip Scan은 항상 유리하지 않습니다. 같은 발표의 90만 건 실습에서 30만 건을 조회할 때는 Buffers가 약 30만으로, Full Scan(12,868)보다 많았습니다.

## 한계
- 14.404초 → 0.002초는 **형변환 제거와 힌트를 함께 적용한 결과**라서 각각의 효과는 분리해 측정하지 않았습니다.
- 튜닝 후 수치는 디스크 읽기가 0인 상태에서 측정했으므로, 캐시 상태에 따라 달라질 수 있습니다.

## 발표 자료
[발표 자료 보기 (3인 팀 발표, 32쪽부터 제 발표)](index-skip-scan.pdf)

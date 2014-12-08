Real example from SQLShare workload using SQL to do interval gymnastics between two sets of sequences.

Example of a typical range join.

```sql

SELECT x.strain, x.chr, x.region as snp_region, x.start_bp as snp_start_bp
    , x.end_bp as snp_end_bp, w.start_bp as nc_start_bp, w.end_bp as nc_end_bp
    , w.category as nc_category
    , CASE WHEN (x.start_bp >= w.start_bp AND x.end_bp <= w.end_bp)
   THEN x.end_bp - x.start_bp + 1
   WHEN (x.start_bp <= w.start_bp AND w.start_bp <= x.end_bp)
   THEN x.end_bp - w.start_bp + 1
   WHEN (x.start_bp <= w.end_bp AND w.end_bp <= x.end_bp)
   THEN w.end_bp - x.start_bp + 1
 END  AS len_overlap

 FROM [koesterj@washington.edu].[hotspots_deserts.tab] x
 INNER JOIN [koesterj@washington.edu].[table_noncoding_positions.tab] w
 ON x.chr = w.chr
 WHERE (x.start_bp >= w.start_bp AND x.end_bp <= w.end_bp)
 OR (x.start_bp <= w.start_bp AND w.start_bp <= x.end_bp)
 OR (x.start_bp <= w.end_bp AND w.end_bp <= x.end_bp)
 ORDER BY x.strain, x.chr ASC, x.start_bp ASC
```

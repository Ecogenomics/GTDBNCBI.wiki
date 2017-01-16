## Percentage of Markers 
Those following commands create 2 temporary tables then display the presence of markers for both Bacterial and Archaeal sets:

> CREATE TEMPORARY TABLE temp_bacterial AS (select genome_id,count(*) as count_bacterial_count from aligned_markers
> where evalue is not NULL and marker_id in (SELECT marker_id from marker_set_contents WHERE set_id = 1)
> GROUP BY genome_id);

> CREATE TEMPORARY TABLE temp_archaea AS (select genome_id,count(*) as count_archaea from aligned_markers where evalue is not NULL and marker_id in (SELECT marker_id from marker_set_contents WHERE set_id = 2) GROUP BY genome_id);

> select ta.genome_id,round(count_archaea::numeric/(SELECT count(*) from marker_set_contents WHERE set_id = 2 GROUP BY set_id)*100,2) as percent_archaea,
> round(count_bacterial_count::numeric/(SELECT count(*) from marker_set_contents WHERE set_id = 1 GROUP BY set_id)*100,2) as percent_bacterial,
> gtdb_domain
> from temp_archaea as ta
> FULL OUTER JOIN temp_bacterial tb on tb.genome_id=ta.genome_id
> LEFT JOIN genomes g on g.id = ta.genome_id
> LEFT JOIN metadata_taxonomy as mt on mt.id = g.id
> WHERE g.id in (SELECT id from genomes where genome_source_id not in (2,3))
> ORDER BY gtdb_domain;
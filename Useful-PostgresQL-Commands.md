## Percentage of Markers 
Those following commands create 2 temporary tables then display the presence of markers for both Bacterial and Archaeal sets:

` CREATE TEMPORARY TABLE temp_bacterial AS (select genome_id,count(*) as count_bacterial_count from aligned_markers
where evalue is not NULL and marker_id in (SELECT marker_id from marker_set_contents WHERE set_id = 1)
GROUP BY genome_id);

CREATE TEMPORARY TABLE temp_archaea AS (select genome_id,count(*) as count_archaea from aligned_markers
where evalue is not NULL and marker_id in (SELECT marker_id from marker_set_contents WHERE set_id = 2)
GROUP BY genome_id); `
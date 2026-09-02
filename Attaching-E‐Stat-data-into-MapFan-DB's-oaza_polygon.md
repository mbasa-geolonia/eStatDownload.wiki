####  These are the steps that can be done to create Database Views that will link various E-Stat statistical datasets into MapFan DB's town_polygon.oaza_polygon dataset. 


* Create schema estat_polygon

```sql
create schema estat_polygon
```

* Install small_area_2020 E-Stat polygon into that schema using the script `download_estat_2020_polygon_data.sh`

* Create a point table containing the center points of the E-Stat polygon and the key_code

```sql
create table estat_poly.pt as SELECT ogc_fid as gid,key_code,ST_SetSRID(ST_Point(x_code,y_code),4612) as geom FROM estat_poly.small_area_2020;
```

* Create a spatial index on the pt geometry column for fast spatial searches.

```sql
create index pt_ndx on estat_poly.pt using gist(geom);
```

* Create a new oaza_polygon table that will contain the E-Stat key_code obtained from the points  in the pt table that is inside the oaza_polygon geometry

```sql
create table estat_poly.oaza_polygon as  
select (select key_code from estat_poly.pt a where ST_Intersects(o.shape,a.geom) order by st_distance(a.geom,st_centroid(o.shape)) limit 1  ) as key_code,o.* from town_polygon.oaza_polygon o ;

```

* Create indexes on the newly created table

```sql
create index oaza_poly_shape on estat_poly.oaza_polygon using gist(shape);
create index oaza_poly_keycode on estat_poly.oaza_polygon(key_code);
```

* Create the Views to link the oaza_polygon with E-Stat statistical data

```sql
create view estat_poly.oaza_estat_v1 as select row_number() over() as gid,a.*,b.shape from estat.t001081 a,estat_poly.oaza_polygon b where a.key_code = left(b.key_code,9);

create view estat_poly.oaza_estat_v2 as select row_number() over() as gid,a.*,b.shape from estat.t001082 a,estat_poly.oaza_polygon b where a.key_code = left(b.key_code,9);

create view estat_poly.oaza_estat_v3 as select row_number() over() as gid,a.*,b.shape from estat.t001083 a,estat_poly.oaza_polygon b where a.key_code = left(b.key_code,9);

create view estat_poly.oaza_estat_v4 as select row_number() over() as gid,a.*,b.shape from estat.t001084 a,estat_poly.oaza_polygon b where a.key_code = left(b.key_code,9);

create view estat_poly.oaza_estat_v5 as select row_number() over() as gid,a.*,b.shape from estat.t001085 a,estat_poly.oaza_polygon b where a.key_code = left(b.key_code,9);

create view estat_poly.oaza_estat_v6 as select row_number() over() as gid,a.*,b.shape from estat.t001086 a,estat_poly.oaza_polygon b where a.key_code = left(b.key_code,9);
```

* Change projection to the more standard `EPSG:4326`

```sql
update estat_poly.oaza_polygon set shape = st_transform(shape,4326);
```
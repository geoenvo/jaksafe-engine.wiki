# Data Preparation
## Pengantar
Tahapan yang perlu dilakukan untuk menambahkan kalkulasi DaLA sampai tingkat RT adalah sebagai berikut:
1. Persiapkan basis data **Main Table** termasuk:
 * boundary (boundary_rw dan boundary_rt)
 * road_exposure
 * building_exposure atau building_exposure_kelas (yang sudah ditambahkan kelas contour delineation)
 * asset 
 * asset_aggregate
 * asumsi_kendaraan
2. Persiapkan **Precalculation Table** di bawah, dengan merunning *script_precalc.sql* dan menghasilkan tabel-tabel berikut:
 * asset_rw_unit
 * asset_rw
 * asset_rw_kelas
 * asset_rw_jalan
 * asset_jalan_kelas
 * kendaraan_rw
 * kendaraan_rw_loss
 * asset_rw_dal
 * kendaraan_rw_kelas

# MAIN TABLE
## BOUNDARY
File original boundary.shp diagregasikan per RW. Dalam fase ini, kita akan meng-agregasikan sampai tingkat RT. Dengan demikian kita akan menghasilkan boundary_rt.shp dan tabel boundary_rt.

### boundary_rw
*Input:*
- RT shapefile (Batas_RW_Update_09032022.shp) data ini didapatkan dari Dinas Citata DKI Jakarta. Data ini akan ditransformasikan menjadi boundary_rw yang sesuai dengan format Main Table yang akan digunakan untuk membuat data asset dan agregat asset per RW.

*Process*
1. Transformasikan Projection data dari **EPSG:4326 - WGS 84** ke **Project CRS:EPSG:4328 - WGS 84 / UTM Zone 48S**
* Vector > Data Management Tools > Reproject Layer > Save as new File boundary_rw.shp
2. Data clean-up:
  - Remove Kab Kep Seribu
  - Clean-up several polygon vertices (akan ketemu vertice yang bikin error pada saat joint dengan data building_exposure_kelas.shp).
3. Rename and Remove several fields:
 - Lakukan perubahan nama field di QGIS menjadi: 
![image](https://user-images.githubusercontent.com/4919662/168070949-37f24e6f-cde0-46f5-9020-581670b13d86.png)

Rename from previous fields:
* rw = WADMRW
* kelurahan = WADMKD
* kecamatan = WADMKC
* kota = WADMKK
* id_rt = KDGPUM
* id_rw = KDFPUM
* id_kel = KDEPUM
* id_kec = KDCPUM
* id_kab = KDPKAB
* area_m2 = hitung luas polygon menggunakan expression dialog dengan geometry $area 

Hasil Shapefile:

### boundary_rt
*Input:*
- RT shapefile (Batas_Administrasi_RT_DKI_Jakarta.shp) data ini didapatkan dari Dinas Citata DKI Jakarta. Data ini akan ditransformasikan menjadi boundary_rt yang sesuai dengan format Main Table yang akan digunakan untuk membuat data asset dan agregat asset per RT.

*Process*
1. Transformasikan Projection data dari **EPSG:4326 - WGS 84** ke **Project CRS:EPSG:4328 - WGS 84 / UTM Zone 48S**
* Vector > Data Management Tools > Reproject Layer > Save as new File boundary_rt.shp
2. Data clean-up:
  - Remove Kab Kep Seribu
  - Clean-up several polygon vertices (akan ketemu vertice yang bikin error pada saat joint dengan data building_exposure_kelas.shp).
3. Rename and Remove several fields:
 - Lakukan perubahan nama field di QGIS menjadi: 
![image](https://user-images.githubusercontent.com/4919662/167994816-04fb1a0e-fc6e-4b8c-8d6e-54ff98334928.png)
Rename from previous fields:
 * id = OBJECTID
 * rt = WADMRT
 * rw = WADMRW
 * kelurahan = WADMKD
 * kecamatan = WADMKC
 * kota = WADMKK
 * id_rt = KDGPUM
 * id_rw = KDFPUM
 * id_kel = KDEPUM
 * id_kec = KDCPUM
 * id_kab = KDPKAB
 * area_m2 = hitung luas polygon menggunakan expression dialog dengan geometry $area 
Hasil Shapefile:

## ASSET BUILDING
**Input:**
Building Exposure shapefile (**building_exposure_kelas.shp**), consist of old [rw] field. Sumber: Folder Delineasi Kontur.
- type of data: Point
- jumlah attribute: 1356528
- Attribute profile:
![image](https://user-images.githubusercontent.com/4919662/168077222-71b2ca06-2fd2-4d07-a4ea-72ab4c6e90a6.png)

**Process:**
Yang dilakukan di sini adalah kita **Join** data **building_exposure_kelas.shp** dengan **boundary_rt**. Kita tidak perlu lagi melakukan join dengan **boundary_rw**, karena di dalam **boundary_rt** sudah tercantum informasi RW.
Vector > Data Management Tools > Joint Attributes by Locations.
![image](https://user-images.githubusercontent.com/4919662/168080047-f88ac261-2b8a-4b77-bef3-520b39e76c2b.png)

*Output:*
asset.shp
record number: 1356528
1. export to postgis:
 - in QGIS drag shp to Browser > PostgreSQL 12 - public
2. Attrubute Clean-up, hasil gabungan join tersebut akan menghasilkan atribut dari kedua file, baik exposure, maupun boundary_rt. Tujuan dari Join ini pada hakikatnya adalah mendapatkan informasi boundary (rt, rw, kelurahan, kecamatan, kota, dan luasan) dari boundary_rt. Untuk itu, kita perlu melakukan attribute clean-ip sebagai berikut:
  - REMOVE: id_0, geom, join_count, target_fid, ID_KEL, KELURAHAN, KECAMATAN, KOTA, RW, id_rw, area_m2_2, id
  - RENAME: rw_2 TO rw; kelurahan_ TO kelurahan; kecamatan_ TO kecamatan; kota_2 TO kota; id_rw_2 TO id_rw; id_kel_2 TO id_kel;
3. ALTER id_rw, id_rt to bigint (before varchar)

# POPULATING PRE-CALC TABLES
Script to be used: script_precalc.sql

Output: 
**ASSET JALAN**
1. asset_rw_unit 
2. asset_rw_kelas
3. asset_rw
4. asset_rw_jalan
5. asset_jalan_kelas

**PRE-CALCULATION DAL MATRIX**

6. asset_rw_calc
7. asset_rw_dal
8. kendaraan_rw
9. kendaraan_rw_kelas
10. kendaraan_rw_loss

## Script Execution
1. Aggregate asset in RW level (asset_rw_unit)
Tabel asset_rw_unit berfungsi untuk mengagregasikan tabel asset (yang jumlah recordnya 1,3jt), menjadi agregasi jumlah aset berkategori unit:
- per kategori aset
- per rw
Tabel ini dibutuhkan untuk menjawab pertanyaan seperti:
- Ada berapa rumah di dalam satu RW?
- Ada berapa SD di dalam satu RW?
Source table: asset

```
drop table if exists asset_rw_unit;
create table asset_rw_unit as 
select id_rw, sector, subsector, asset, rw, kelurahan, kecamatan, kota, kelas, count(id_asset) as total_asset, sum(area_m2) as total_area_m2
from asset 
GROUP BY sector, subsector, asset, kota, kecamatan, kelurahan, rw, id_rw, kelas
```

Result asset_rw_unit : 38871 record

2. asset_rw_kelas
Mirip dengan tabel asset_rw_unit di atas, Tabel agregat ini berfungsi untuk mengagregasikan jumlah unit asset per rw, namun juga menampilkan jumlah unit asset per kelas hazard (A1, A2, A3).

```
-- Buat table gabungan asset_rw_kelas (asset_rw_agg, asset_rw_unit, dan asset_rw_jalan)
	drop table if exists asset_rw_kelas;
	create table asset_rw_kelas(
	id_rw bigint,
	sector varchar(100),
	subsector varchar(50),
	asset varchar(50),
	rw varchar(50),
	kelurahan varchar(50),
	kecamatan varchar(100),
	kota varchar(100),
	total_asset1 bigint,
	total_asset2 bigint,
	total_asset3 bigint,
	total_asset bigint,
	total_area1 double precision,
	total_area2 double precision,
	total_area3 double precision,
	total_area double precision
	); 
	--insert 1
	--kelas A1
	 insert into asset_rw_kelas
	select id_rw, sector, subsector, asset, rw, kelurahan, 
	kecamatan, kota, total_asset, '0', '0', '0', total_area_m2, '0', '0', '0' from asset_rw_unit
	where kelas in ('A1') ;
	--kelas A2
	insert into asset_rw_kelas
	select id_rw, sector, subsector, asset, rw, kelurahan, 
	kecamatan, kota, '0', total_asset, '0', '0', '0', total_area_m2, '0', '0' from asset_rw_unit
	where kelas in ('A2') ;
	--kelas A3
	insert into asset_rw_kelas
	select id_rw, sector, subsector,asset, rw, kelurahan, 
	kecamatan, kota, '0', '0', total_asset, '0', '0', '0', total_area_m2, '0' from  asset_rw_unit
	where kelas in ('A3');
	--kelas is null
	insert into asset_rw_kelas
	select id_rw, sector, subsector,asset, rw, kelurahan, 
	kecamatan, kota, '0', '0', '0', total_asset, '0', '0', '0', total_area_m2 from  asset_rw_unit
	where kelas is null;
```

Result asset_rw_kelas: 38871

3. Gabungkan asset_rw_agg, asset_rw_unit, dan asset_rw_jalan
```	
        drop table if exists asset_rw;
	create table asset_rw(
	id_rw bigint,
	sector varchar(100),
	subsector varchar(50),
	asset varchar(50),
	rw varchar(50),
	kelurahan varchar(50),
	kecamatan varchar(100),
	kota varchar(100),
	total_asset1 double precision,
	total_asset2 double precision,
	total_asset3 double precision,
	total_asset double precision,
	unit_type varchar(3) default 'U'
	); 
	--insert 1
	--luas
	insert into asset_rw
	select id_rw, sector, subsector, asset, rw, kelurahan, 
	kecamatan, kota, total_area1, total_area2, total_area3, total_area, 'A' from asset_rw_kelas
	where asset in ('HUTAN KOTA', 'RTH', 'KUBURAN_MAKAM', 'RAWA', 'DANAU', 'SITU', 'WADUK', 'TAMAN', 'TANAH KOSONG', 'KOLAM_EMPANG', 'SAWAH','KEBUN') ;
	--unit
	insert into asset_rw
	select id_rw, sector, subsector, asset, rw, kelurahan, 
	kecamatan, kota, total_asset1, total_asset2, total_asset3, total_asset, 'U' from asset_rw_kelas
	where asset not in ('HUTAN KOTA', 'RTH', 'KUBURAN_MAKAM', 'RAWA', 'DANAU', 'SITU', 'WADUK', 'TAMAN', 'TANAH KOSONG', 'KOLAM_EMPANG', 'SAWAH','KEBUN') ;
	--insert3
	insert into asset_rw
	select id_rw, sector, subsector, asset, 
	rw, kelurahan, kecamatan, kota, (total_asset/3), (total_asset/3), (total_asset/3), total_asset,
	'U' from asset_rw_agg;
```
Result asset_rw: 38871

4. asset_rw_jalan
Sebelum mengeksekusi script  di bawah ini, pastikan restore/import table road dari database utama.
```
drop table if exists asset_rw_jalan;
create table asset_rw_jalan as
select id_rw, 'INFRASTRUKTUR' as sector, 'TRANSPORTASI' as subsector, 'JALAN' as asset, rw, kelurahan, kecamatan, kota, sum(length) as total_length_m, kelas
from road 
GROUP BY kota, kecamatan, kelurahan, rw, id_rw, kelas
order by kota, kecamatan, kelurahan, rw, kelas;
```

Result asset_rw_jalan: 9539

5. asset_jalan_kelas

```
drop table if exists asset_jalan_kelas;
create table asset_jalan_kelas(
id_rw bigint,
sector varchar(100),
subsector varchar(50),
asset varchar(50),
rw varchar(50),
kelurahan varchar(50),
kecamatan varchar(100),
kota varchar(100),
total_length1 double precision,
total_length2 double precision,
total_length3 double precision,
total_length double precision
); 
--insert 1
--kelas A1
insert into asset_jalan_kelas
select id_rw, sector, subsector, asset, rw, kelurahan, 
kecamatan, kota, total_length_m, 0, 0, 0 from asset_rw_jalan
where kelas in ('A1') ;
--kelas A2
insert into asset_jalan_kelas
select id_rw, sector, subsector, asset, rw, kelurahan, 
kecamatan, kota, 0, total_length_m, 0, 0 from asset_rw_jalan
where kelas in ('A2') ;
--kelas A3
insert into asset_jalan_kelas
select id_rw, sector, subsector, asset, rw, kelurahan, 
kecamatan, kota, 0, 0, total_length_m, 0 from asset_rw_jalan
where kelas in ('A3');
--kelas is null
insert into asset_jalan_kelas
select id_rw, sector, subsector, asset, rw, kelurahan, 
kecamatan, kota, 0, 0, 0, total_length_m from asset_rw_jalan
where kelas is null;

--gabungkan asset_rw_jalan ke asset_rw
--delete data jalan lama dari asset_rw
delete from asset_rw
where asset = 'JALAN';
--insert data jalan
insert into asset_rw
select id_rw, sector, subsector,asset, rw, kelurahan, 
kecamatan, kota, total_length1, total_length2, total_length3, total_length, 'L' from asset_jalan_kelas;
```
Result: 9539

**PRE-CALCULATION DAL MATRIX**
6. asset_rw_calc

```
-- pre calculation dal RW
-- asset_rwjoin dal_matrix
DROP TABLE if exists asset_rw_calc;
CREATE TABLE asset_rw_calc(
	id_rw bigint,
	sector varchar(100),
	subsector varchar(100),
	asset varchar(100),
	rw varchar(50),
	kelurahan varchar(50),
	kecamatan varchar(50),
	kota varchar(50),
	unit_type varchar(3),
	total_asset1 double precision,
	total_asset2 double precision,
	total_asset3 double precision,
	total_asset double precision,
	tda1 double precision,
	tda2 double precision,
	tda3 double precision,
	tda4 double precision,
	tdb1 double precision,
	tdb2 double precision,
	tdb3 double precision,
	tdb4 double precision,
	tdc1 double precision,
	tdc2 double precision,
	tdc3 double precision,
	tdc4 double precision,
	tdd1 double precision,
	tdd2 double precision,
	tdd3 double precision,
	tdd4 double precision,
	tla1 double precision,
	tla2 double precision,
	tla3 double precision,
	tla4 double precision,
	tlb1 double precision,
	tlb2 double precision,
	tlb3 double precision,
	tlb4 double precision,
	tlc1 double precision,
	tlc2 double precision,
	tlc3 double precision,
	tlc4 double precision,
	tld1 double precision,
	tld2 double precision,
	tld3 double precision,
	tld4 double precision
	);

insert into asset_rw_calc
select id_rw, sector, asset_rw.subsector, asset_rw.asset, rw,
kelurahan, kecamatan, kota, asset_rw.unit_type, total_asset1, total_asset2, total_asset3, total_asset,
da1*total_asset3 as tda1,
(da2*total_asset3)+(da1*total_asset2) as tda2,
(da3*total_asset3)+(da2*total_asset2)+(da1*total_asset1) as tda3,
(da4*total_asset3)+(da4*total_asset2)+(da4*total_asset1)+(da4*total_asset) as tda4,
db1*total_asset3 as tdb1,
(db2*total_asset3)+(db1*total_asset2) as tdb2,
(db3*total_asset3)+(db2*total_asset2)+(db1*total_asset1) as tdb3,
(db4*total_asset3)+(db4*total_asset2)+(db4*total_asset1)+(db4*total_asset) as tdb4,
dc1*total_asset3 as tdc1,
(dc2*total_asset3)+(dc1*total_asset2) as tdc2,
(dc3*total_asset3)+(dc2*total_asset2)+(dc1*total_asset1) as tdc3,
(dc4*total_asset3)+(dc4*total_asset2)+(dc4*total_asset1)+(dc4*total_asset) as tdc4,
dd1*total_asset3 as tdd1,
(dd2*total_asset3)+(dd1*total_asset2) as tdd2,
(dd3*total_asset3)+(dd2*total_asset2)+(dd1*total_asset1) as tdd3,
(dd4*total_asset3)+(dd4*total_asset2)+(dd4*total_asset1)+(dd4*total_asset) as tda4,
la1*total_asset3 as tla1,
(la2*total_asset3)+(la1*total_asset2) as tla2,
(la3*total_asset3)+(la2*total_asset2)+(la1*total_asset1) as tla3,
(la4*total_asset3)+(la4*total_asset2)+(la4*total_asset1)+(la4*total_asset) as tla4,
lb1*total_asset3 as tlb1,
(lb2*total_asset3)+(lb1*total_asset2) as tlb2,
(lb3*total_asset3)+(lb2*total_asset2)+(lb1*total_asset1) as tlb3,
(lb4*total_asset3)+(lb4*total_asset2)+(lb4*total_asset1)+(lb4*total_asset) as tla4,
lc1*total_asset3 as tlc1,
(lc2*total_asset3)+(lc1*total_asset2) as tlc2,
(lc3*total_asset3)+(lc2*total_asset2)+(lc1*total_asset1) as tlc3,
(lc4*total_asset3)+(lc4*total_asset2)+(lc4*total_asset1)+(lc4*total_asset) as tlc4,
ld1*total_asset3 as tld1,
(ld2*total_asset3)+(ld1*total_asset2) as tld2,
(ld3*total_asset3)+(ld2*total_asset2)+(ld1*total_asset1) as tld3,
(ld4*total_asset3)+(ld4*total_asset2)+(ld4*total_asset1)+(ld4*total_asset) as tld4
from asset_rw
left join dal_matrix on (asset_rw.asset = dal_matrix.asset);
```
Result asset_rw_calc: 48410

7. asset_rw_dal

```
DROP table if exists asset_rw_dal;
CREATE TABLE asset_rw_dal(
	id_rw bigint,
	sector varchar(100),
	subsector varchar(100),
	asset varchar(100),
	rw varchar(50),
	kelurahan varchar(50),
	kecamatan varchar(50),
	kota varchar(50),
	unit_type varchar(3),
	total_asset double precision,
	tda1 double precision,
	tda2 double precision,
	tda3 double precision,
	tda4 double precision,
	tdb1 double precision,
	tdb2 double precision,
	tdb3 double precision,
	tdb4 double precision,
	tdc1 double precision,
	tdc2 double precision,
	tdc3 double precision,
	tdc4 double precision,
	tdd1 double precision,
	tdd2 double precision,
	tdd3 double precision,
	tdd4 double precision,
	tla1 double precision,
	tla2 double precision,
	tla3 double precision,
	tla4 double precision,
	tlb1 double precision,
	tlb2 double precision,
	tlb3 double precision,
	tlb4 double precision,
	tlc1 double precision,
	tlc2 double precision,
	tlc3 double precision,
	tlc4 double precision,
	tld1 double precision,
	tld2 double precision,
	tld3 double precision,
	tld4 double precision
);

insert into asset_rw_dal
select id_rw, sector, subsector, asset, rw,
kelurahan, kecamatan, kota, unit_type, (total_asset1 + total_asset2 + total_asset3 + total_asset) as total_asset, tda1,
tda2, tda3, tda4, tdb1, tdb2, tdb3, tdb4, tdc1, tdc2, tdc3, tdc4,
tdd1, tdd2, tdd3, tdd4, tla1, tla2, tla3, tla4, tlb1, tlb2, tlb3,
tlb4, tlc1, tlc2, tlc3, tlc4, tld1, tld2, tld3, tld4
from asset_rw_calc;
```

Result: 48410

8. kendaraan_rw
```
drop table if exists kendaraan_rw;
create table kendaraan_rw as
select id_rw, kota, kecamatan, kelurahan, rw, kelas,
sum(motor*length) sum_motor,sum(mobil*length) sum_mobil,sum(angkot*length) sum_angkot, sum(bus_sedang*length) sum_bus_sedang,
sum(bus_besar*length) sum_bus_besar, sum(truck*length) sum_truck, sum(lainnya*length) sum_lainnya,
sum(length) sum_length, sum(lajur) sum_lajur, sum(length/5*lajur) length_lajur from road
group by id_rw, kota, kecamatan, kelurahan, rw, kelas;
```
Result: 9539

9. kendaraan_rw_kelas
```
drop table if exists kendaraan_rw_kelas;
CREATE TABLE kendaraan_rw_kelas
(
  id_rw bigint,
  sector character varying(200),
  subsector character varying(200),
  asset character varying(200),
  rw character varying(50),
  kelurahan character varying(50),
  kecamatan character varying(50),
  kota character varying(50),
  sum_motor1 numeric,
  sum_motor2 numeric,
  sum_motor3 numeric,
  sum_motor numeric,
  sum_mobil1 numeric,
  sum_mobil2 numeric,
  sum_mobil3 numeric,
  sum_mobil numeric,
  sum_angkot1 numeric,
  sum_angkot2 numeric,
  sum_angkot3 numeric,
  sum_angkot numeric,
  sum_bus_sedang1 numeric,
  sum_bus_sedang2 numeric,
  sum_bus_sedang3 numeric,
  sum_bus_sedang numeric,
  sum_bus_besar1 numeric,
  sum_bus_besar2 numeric,
  sum_bus_besar3 numeric,
  sum_bus_besar numeric,
  sum_truck1 numeric,
  sum_truck2 numeric,
  sum_truck3 numeric,
  sum_truck numeric,
  sum_length1 numeric,
  sum_length2 numeric,
  sum_length3 numeric,
  summ_length numeric,
  sum_lainnya1 numeric,
  sum_lainnya2 numeric,
  sum_lainnya3 numeric,
  sum_lainnya numeric,
  sum_lajur1 numeric,
  sum_lajur2 numeric,
  sum_lajur3 numeric,
  sum_lajur numeric,
  length_lajur1 numeric,
  length_lajur2 numeric,
  length_lajur3 numeric,
  length_lajur numeric
  );

--insert into kendaraan_rw_kelas
--insert 1
--kelas A1
  insert into kendaraan_rw_kelas
  select id_rw, 'INFRASTRUKTUR' sector, 'TRANSPORTASI' subsector, 'KENDARAAN' asset, rw, kelurahan, 
  kecamatan, kota, sum_motor, 0, 0, 0, sum_mobil, 0, 0, 0,
  sum_angkot, 0, 0, 0, sum_bus_sedang, 0, 0, 0,
  sum_bus_besar, 0, 0, 0, sum_truck, 0, 0, 0,
  sum_length, 0, 0, 0, sum_lainnya, 0, 0, 0,
  sum_lajur, 0, 0, 0, length_lajur, 0, 0, 0
  from kendaraan_rw
  where kelas in ('A1');
--kelas A2
  insert into kendaraan_rw_kelas
  select id_rw, 'INFRASTRUKTUR' sector, 'TRANSPORTASI' subsector, 'KENDARAAN' asset, rw, kelurahan, 
  kecamatan, kota, 0, sum_motor, 0, 0, 0, sum_mobil , 0, 0,
  0, sum_angkot, 0, 0, 0, sum_bus_sedang, 0, 0,
  0, sum_bus_besar, 0, 0, 0, sum_truck, 0, 0,
  0, sum_length, 0, 0, 0, sum_lainnya, 0, 0,
  0, sum_lajur, 0, 0, 0, length_lajur, 0, 0
  from kendaraan_rw
  where kelas in ('A2') ;
--kelas A3
  insert into kendaraan_rw_kelas
  select id_rw, 'INFRASTRUKTUR' sector, 'TRANSPORTASI' subsector, 'KENDARAAN' asset, rw, kelurahan, 
  kecamatan, kota, 0, 0, sum_motor, 0, 0, 0 , sum_mobil, 0,
  0, 0, sum_angkot, 0, 0, 0, sum_bus_sedang, 0,
  0, 0, sum_bus_besar, 0, 0, 0, sum_truck, 0,
  0, 0, sum_length, 0, 0, 0, sum_lainnya, 0,
  0, 0, sum_lajur, 0,0, 0, length_lajur, 0
  from kendaraan_rw
  where kelas in ('A3') ;
--kelas A4 atau null
  insert into kendaraan_rw_kelas
  select id_rw, 'INFRASTRUKTUR' sector, 'TRANSPORTASI' subsector, 'KENDARAAN' asset, rw, kelurahan, 
  kecamatan, kota, 0, 0, 0, sum_motor, 0, 0 , 0, sum_mobil,
  0, 0, 0,sum_angkot, 0, 0, 0, sum_bus_sedang,
  0, 0, 0, sum_bus_besar, 0, 0, 0, sum_truck,
  0, 0, 0, sum_length, 0, 0, 0, sum_lainnya,
  0, 0, 0, sum_lajur, 0, 0, 0, length_lajur
  from kendaraan_rw
  where kelas is null ;
```
Result: 2634

10. kendaraan_rw_loss
```
drop table if exists kendaraan_rw_loss;
CREATE TABLE kendaraan_rw_loss
(
  id_rw bigint,
  sector character varying(200),
  subsector character varying(200),
  asset character varying(200),
  rw character varying(50),
  kelurahan character varying(50),
  kecamatan character varying(50),
  kota character varying(50),
  tla1 double precision,
  tla2 double precision,
  tla3 double precision,
  tla4 double precision,
  tlb1 double precision,
  tlb2 double precision,
  tlb3 double precision,
  tlb4 double precision,
  tlc1 double precision,
  tlc2 double precision,
  tlc3 double precision,
  tlc4 double precision,
  tld1 double precision,
  tld2 double precision,
  tld3 double precision,
  tld4 double precision
);
insert into kendaraan_rw_loss  
select id_rw, sector, subsector, asset, rw, kelurahan, kecamatan, kota, 
((sum_bus_besar3*0.5*(select a1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select a1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang3*0.5*(select a1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select a1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot3*0.5*(select a1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select a1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur3*(select a1 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM')
tla1,

(((sum_bus_besar3*0.5*(select a2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select a2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang3*0.5*(select a2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select a2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot3*0.5*(select a2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select a2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur3*(select a2 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM')) +
(((sum_bus_besar2*0.5*(select a1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select a1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang2*0.5*(select a1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select a1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot2*0.5*(select a1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select a1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur2*(select a1 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM'))
tla2,

(((sum_bus_besar3*0.5*(select a3 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select a3 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang3*0.5*(select a3 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select a3 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot3*0.5*(select a3 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select a3 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur3*(select a3 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM'))+
(((sum_bus_besar2*0.5*(select a2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select a2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang2*0.5*(select a2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select a2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot2*0.5*(select a2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select a2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur2*(select a2 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM')) +
(((sum_bus_besar1*0.5*(select a1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select a1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang1*0.5*(select a1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select a1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot1*0.5*(select a1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select a1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur1*(select a1 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM'))
tla3,

(((sum_bus_besar*0.5*(select a4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select a4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang*0.5*(select a4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select a4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot*0.5*(select a4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select a4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur*(select a4 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM'))+
(((sum_bus_besar1*0.5*(select a4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select a4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang1*0.5*(select a4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select a4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot1*0.5*(select a4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select a4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur1*(select a4 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM'))+
(((sum_bus_besar2*0.5*(select a4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select a4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang2*0.5*(select a4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select a4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot2*0.5*(select a4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select a4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur2*(select a4 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM'))+
(((sum_bus_besar3*0.5*(select a4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select a4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang3*0.5*(select a4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select a4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot3*0.5*(select a4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select a4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur3*(select a4 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM'))
tla4,

((sum_bus_besar3*0.5*(select b1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select b1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang3*0.5*(select b1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select b1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot3*0.5*(select b1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select b1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur3*(select b1 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM')
tlb1,

(((sum_bus_besar3*0.5*(select b2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select b2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang3*0.5*(select b2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select b2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot3*0.5*(select b2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select b2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur3*(select b2 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM')) +
(((sum_bus_besar2*0.5*(select b1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select b1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang2*0.5*(select b1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select b1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot2*0.5*(select b1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select b1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur2*(select b1 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM'))
tlb2,

(((sum_bus_besar3*0.5*(select b3 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select b3 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang3*0.5*(select b3 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select b3 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot3*0.5*(select b3 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select b3 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur3*(select b3 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM'))+
(((sum_bus_besar2*0.5*(select b2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select b2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang2*0.5*(select b2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select b2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot2*0.5*(select b2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select b2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur2*(select b2 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM')) +
(((sum_bus_besar1*0.5*(select b1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select b1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang1*0.5*(select b1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select b1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot1*0.5*(select b1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select b1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur1*(select b1 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM'))
tlb3,

(((sum_bus_besar*0.5*(select b4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select b4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang*0.5*(select b4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select b4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot*0.5*(select b4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select b4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur*(select b4 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM'))+
(((sum_bus_besar1*0.5*(select b4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select b4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang1*0.5*(select b4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select b4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot1*0.5*(select b4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select b4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur1*(select b4 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM'))+
(((sum_bus_besar2*0.5*(select b4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select b4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang2*0.5*(select b4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select b4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot2*0.5*(select b4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select b4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur2*(select b4 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM'))+
(((sum_bus_besar3*0.5*(select b4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select b4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang3*0.5*(select b4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select b4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot3*0.5*(select b4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select b4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur3*(select b4 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM'))
tlb4,

((sum_bus_besar3*0.5*(select c1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select c1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang3*0.5*(select c1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select c1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot3*0.5*(select c1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select c1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur3*(select c1 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM')
tlc1,

(((sum_bus_besar3*0.5*(select c2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select c2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang3*0.5*(select c2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select c2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot3*0.5*(select c2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select c2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur3*(select c2 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM')) +
(((sum_bus_besar2*0.5*(select c1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select c1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang2*0.5*(select c1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select c1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot2*0.5*(select c1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select c1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur2*(select c1 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM'))
tlc2,

(((sum_bus_besar3*0.5*(select c3 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select c3 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang3*0.5*(select c3 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select c3 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot3*0.5*(select c3 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select c3 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur3*(select c3 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM'))+
(((sum_bus_besar2*0.5*(select c2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select c2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang2*0.5*(select c2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select c2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot2*0.5*(select c2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select c2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur2*(select c2 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM')) +
(((sum_bus_besar1*0.5*(select c1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select c1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang1*0.5*(select c1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select c1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot1*0.5*(select c1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select c1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur1*(select c1 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM'))
tlc3,

(((sum_bus_besar*0.5*(select c4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select c4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang*0.5*(select c4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select c4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot*0.5*(select c4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select c4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur*(select c4 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM'))+
(((sum_bus_besar1*0.5*(select c4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select c4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang1*0.5*(select c4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select c4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot1*0.5*(select c4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select c4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur1*(select c4 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM'))+
(((sum_bus_besar2*0.5*(select c4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select c4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang2*0.5*(select c4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select c4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot2*0.5*(select c4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select c4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur2*(select c4 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM'))+
(((sum_bus_besar3*0.5*(select c4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select c4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang3*0.5*(select c4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select c4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot3*0.5*(select c4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select c4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur3*(select c4 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM'))
tlc4,

((sum_bus_besar3*0.5*(select d1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select d1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang3*0.5*(select d1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select d1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot3*0.5*(select d1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select d1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur3*(select d1 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM')
tld1,

(((sum_bus_besar3*0.5*(select d2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select d2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang3*0.5*(select d2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select d2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot3*0.5*(select d2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select d2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur3*(select d2 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM')) +
(((sum_bus_besar2*0.5*(select d1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select d1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang2*0.5*(select d1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select d1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot2*0.5*(select d1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select d1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur2*(select d1 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM'))
tld2,

(((sum_bus_besar3*0.5*(select d3 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select d3 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang3*0.5*(select d3 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select d3 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot3*0.5*(select d3 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select d3 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur3*(select d3 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM'))+
(((sum_bus_besar2*0.5*(select d2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select d2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang2*0.5*(select d2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select d2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot2*0.5*(select d2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select d2 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur2*(select d2 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM')) +
(((sum_bus_besar1*0.5*(select d1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select d1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang1*0.5*(select d1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select d1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot1*0.5*(select d1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select d1 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur1*(select d1 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM'))
tld3,

(((sum_bus_besar*0.5*(select d4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select d4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang*0.5*(select d4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select d4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot*0.5*(select d4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select d4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur*(select d4 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM'))+
(((sum_bus_besar1*0.5*(select d4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select d4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang1*0.5*(select d4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select d4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot1*0.5*(select d4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select d4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur1*(select d4 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM'))+
(((sum_bus_besar2*0.5*(select d4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select d4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang2*0.5*(select d4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select d4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot2*0.5*(select d4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select d4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur2*(select d4 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM'))+
(((sum_bus_besar3*0.5*(select d4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
40*(select d4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*9000) +
(sum_bus_sedang3*0.5*(select d4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*0.7*
20*(select d4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*4000) +
(sum_angkot3*0.5*(select d4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Volume Angkutan Umum')*
8*(select d4 from asumsi_kendaraan where asumsi_kendaraan = 'Penurunan Kapasitas Angkutan Umum')*3500)) + 
length_lajur3*(select d4 from asumsi_kendaraan where asumsi_kendaraan = 'Kerugian BBM'))
tld4
from kendaraan_rw_kelas;
```
Result: 9539

### REFERENSI
MANUAL OPERASIONAL PEMELIHARAAN DATABASE JAKSAFE (PDF) - 5 Nov 2015
[MANUAL UPDATE DATA JAKSAFE.pdf](https://github.com/geoenvo/jaksafe-engine/files/8677482/MANUAL.UPDATE.DATA.JAKSAFE.pdf)

### Catatan
Data QC:
 - kode rw berbeda dengan 
 - nama kelurahan berbeda
   - SUKA PURA ~ SUKAPURA (beda penamaan)
   - JELAMBAR ~ WIJAYA KUSUMA (pemekaran/ganti kelurahan/memang salah?)


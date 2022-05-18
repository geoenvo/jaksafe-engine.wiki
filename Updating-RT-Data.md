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

# ASSET BUILDING
**Input:**
Building Exposure shapefile (building_exposure_kelas.shp), consist of old [rw] field. Sumber: Folder Delineasi Kontur.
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
4. Execute script_precalc.sql

### Script Execution Result

**script_precalc.sql**
Output: 
a. asset_rw_unit 
b. asset_rw_kelas
c. asset_rw

1. Aggregate asset in RW level
Source table asset
```
drop table if exists asset_rw_unit;
create table asset_rw_unit as 
select id_rw, sector, subsector, asset, rw, kelurahan, kecamatan, kota, kelas, count(id_asset) as total_asset, sum(area_m2) as total_area_m2
from asset 
GROUP BY sector, subsector, asset, kota, kecamatan, kelurahan, rw, id_rw, kelas
```

Result asset_rw_unit : 38871 record

2. Buat table gabungan asset_rw_kelas (asset_rw_agg, asset_rw_unit, dan asset_rw_jalan)

```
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

Result: 9539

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
```
Result: 

6. Gabungkan asset_rw_jalan ke asset_rw & delete data jalan lama dari asset_rw

```
delete from asset_rw
where asset = 'JALAN';
--insert data jalan
insert into asset_rw
select id_rw, sector, subsector,asset, rw, kelurahan, 
kecamatan, kota, total_length1, total_length2, total_length3, total_length, 'L' from asset_jalan_kelas;
```
Result: 

### REFERENSI
MANUAL OPERASIONAL PEMELIHARAAN DATABASE JAKSAFE (PDF) - 5 Nov 2015
[MANUAL UPDATE DATA JAKSAFE.pdf](https://github.com/geoenvo/jaksafe-engine/files/8677482/MANUAL.UPDATE.DATA.JAKSAFE.pdf)

### Catatan
Data QC:
 - kode rw berbeda dengan 
 - nama kelurahan berbeda
   - SUKA PURA ~ SUKAPURA (beda penamaan)
   - JELAMBAR ~ WIJAYA KUSUMA (pemekaran/ganti kelurahan/memang salah?)


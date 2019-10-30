# Queries to run
create table geoname (
    geonameid   INT,
    name text,
    asciiname text,
    alternatenames TEXT,
    latitude FLOAT,
    longitude FLOAT,
    fclass CHAR(1),
    fcode text,
    country text,
    cc2 text,
    admin1 text,
    admin2 text,
    admin3 text,
    admin4 text,
    population BIGINT,
    elevation INT,
    gtopo30 INT,
    timezone text,
    moddate DATE
 );

create table alternatename (
    alternatenameId INT,
    geonameid INT,
    isoLanguage text,
    alternateName text,
    isPreferredName BOOLEAN,
    isShortName BOOLEAN,
    isColloquial BOOLEAN,
    isHistoric BOOLEAN
 );

create table "countryinfo" (
    iso_alpha2 text,
    iso_alpha3 text,
    iso_numeric INT,
    fips_code text,
    name text,
    capital text,
    areainsqkm DOUBLE PRECISION,
    population INT,
    continent text,
    tld text,
    currencycode text,
    currencyname text,
    phone text,
    postalcode text,
    postalcoderegex text,
    languages text,
    geonameId INT,
    neighbors text,
    equivfipscode text
 );

CREATE TABLE iso_languagecodes(
    iso_639_3 text,
    iso_639_2 text,
    iso_639_1 text,
    language_name text
 );

CREATE TABLE admin2CodesAscii (
    code text,
    name TEXT,
    nameAscii TEXT,
    geonameid INT
 );

CREATE TABLE featureCodes (
    code text,
    name text,
    description TEXT
 );

CREATE TABLE timeZones (
	countrycode text,
    timeZoneId text,
    GMT_offset NUMERIC(3,1),
    DST_offset NUMERIC(3,1),
    raw_offset NUMERIC(3,1)
 );

CREATE TABLE postalcodes (
    countrycode text,
    postalcode  text,
    placename   text,
    admin1name  text,
    admin1code  text,
    admin2name  text,
    admin2code  text,
    admin3name  text,
    admin3code  text,
    latitude    FLOAT,
    longitude   FLOAT,
    accuracy    SMALLINT
 );


\copy geoname (geonameid,name,asciiname,alternatenames,latitude,longitude,fclass,fcode,country,cc2,admin1,admin2,admin3,admin4,population,elevation,gtopo30,timezone,moddate) from '/home/dothis/geonames/allCountries.txt' null as '';
\copy alternatename  (alternatenameid,geonameid,isolanguage,alternatename,ispreferredname,isshortname,iscolloquial,ishistoric) from '/home/dothis/geonames/alternateNames.txt' null as '';
\copy countryinfo (iso_alpha2,iso_alpha3,iso_numeric,fips_code,name,capital,areainsqkm,population,continent,tld,currencycode,currencyname,phone,postalcode,postalcoderegex,languages,geonameid,neighbors,equivfipscode) from '/home/dothis/geonames/countryInfo.txt' null as '';
\copy iso_languagecodes (iso_639_3,iso_639_2,iso_639_1,language_name) from '/home/dothis/geonames/iso-languagecodes.txt' null as '';
\copy admin2CodesAscii (code,name,nameAscii,geonameid) from '/home/dothis/geonames/admin2Codes.txt' null as '';
\copy featureCodes (code,name,description) from '/home/dothis/geonames/featureCodes_en.txt' null as '';
\copy timeZones (timeZoneId,GMT_offset,DST_offset,raw_offset) from '/home/dothis/geonames/timeZones.txt' null as '';
\copy postalcodes (countrycode,postalcode,placename,admin1name,admin1code,admin2name,admin2code,admin3name,admin3code,latitude,longitude,accuracy) from '/home/dothis/geonames/postalcodes/allCountries.txt' null as '';


ALTER TABLE ONLY alternatename ADD CONSTRAINT pk_alternatenameid PRIMARY KEY (alternatenameid);
ALTER TABLE ONLY geoname ADD CONSTRAINT pk_geonameid PRIMARY KEY (geonameid);
ALTER TABLE ONLY countryinfo ADD CONSTRAINT pk_iso_alpha2 PRIMARY KEY (iso_alpha2);
ALTER TABLE ONLY countryinfo ADD CONSTRAINT fk_geonameid FOREIGN KEY (geonameid) REFERENCES geoname(geonameid);
ALTER TABLE ONLY alternatename ADD CONSTRAINT fk_geonameid FOREIGN KEY (geonameid) REFERENCES geoname(geonameid);

SELECT AddGeometryColumn ('public','geoname','the_geom',4326,'POINT',2);
UPDATE geoname SET the_geom = ST_PointFromText('POINT(' || longitude || ' ' || latitude || ')', 4326);
CREATE INDEX idx_geoname_the_geom ON public.geoname USING gist(the_geom);
SELECT AddGeometryColumn ('public','postalcodes','the_geom',4326,'POINT',2);
UPDATE postalcodes SET the_geom = ST_PointFromText('POINT(' || longitude || ' ' || latitude || ')', 4326);
CREATE INDEX idx_postalcodes_the_geom ON public.postalcodes USING gist(the_geom);

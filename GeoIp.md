update: the GeoIP described below was the initial boot strap usecase for all of RelaxFactory's plumbing.  unfortunately due to time constraints it was not portable to the current revision of infrstructure and this is preserved as a legacy wiki page.

Geoip self bootstraps and indexes a binary search binary index to the csv records.

blobs are store in 

* /<prefix>geoip/current/locations.csv
* /<prefix>geoip/current/index

index is stored as a pair of 32 bit ints in java native ordering for each ordered block.  bootstrap will populate the database blobs and server initialization will reload when present. 


deleting the db geoip instance will repopulate on next startup.

todo:

1. add threadlocal city geo-ip cookie
1. add geoip to session based logging

 
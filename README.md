# HE204173_LE-DINH-SON_Captone_Final
you need to run these commands to combine the files:
cd P5_FULL_PROJECT_PARTS

cat *.tar.gz.part_* > LEDINHSON_HE204173_P5_CAPSTONE_FULL_FINAL_V2.tar.gz

sha256sum -c *.sha256

tar -xzf LEDINHSON_HE204173_P5_CAPSTONE_FULL_FINAL_V2.tar.gz

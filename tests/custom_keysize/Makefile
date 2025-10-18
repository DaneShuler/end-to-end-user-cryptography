pass: ../../uploads/gpg2_key.asc
	gpg2 --list-keys $(cat $<) | grep "rsa4096" && echo 100 >pass

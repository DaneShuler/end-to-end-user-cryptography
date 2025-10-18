pass: ../../uploads/gpg2_key.asc
	num1=$$(gpg2 --check-signatures |& grep gpg: | head -1 | cut -d " " -f 2) && \
	num2=$$(gpg2 --check-signatures |& grep gpg: | tail -1 | cut -d " " -f 2) && \
	python3 -c "import sys; sys.exit(1) if ($$num1 + $$num2) < 5 else 'pass'" && echo 100 >pass

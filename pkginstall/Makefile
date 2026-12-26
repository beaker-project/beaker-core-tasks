# The toplevel namespace within which the test lives.
TOPLEVEL_NAMESPACE=/distribution

# The name of the package under test:
PACKAGE_NAME=pkginstall

# The path of the test below the package:
RELATIVE_PATH=$(PACKAGE_NAME)

# The test version:
export RHTS_RPM_NAME=rh-tests-distribution-pkginstall
export TESTVERSION=1.2

# The test namespace as it will appear:
export TEST=$(TOPLEVEL_NAMESPACE)/$(RELATIVE_PATH)

# Built executables should be added here:
BUILT_FILES=$(METADATA)

# the list of files that will be added to the test rpm:
FILES=$(BUILT_FILES) runtest.sh pkginfo.pl Makefile

TEST_DIR=/mnt/tests$(TEST)

build: $(BUILT_FILES)

clean:
	rm -rf ./mnt
	rm -f *~ $(BUILT_FILES)
	rm -f rh-tests-distribution-kernelinstall*.noarch.rpm

run: build
	chmod a+x ./runtest.sh ./pkginfo.pl
	./runtest.sh

# Include global Makefile targets
include /usr/share/rhts/lib/rhts-make.include

# Generate the testinfo.desc here:
$(METADATA):
	@touch $(METADATA)
	@echo "Owner:		Gurhan Ozen <gozen@redhat.com>" > $(METADATA)
	@echo "Name:		$(TEST)"		>> $(METADATA)
	@echo "Path:		$(TEST_DIR)"		>> $(METADATA)
	@echo "TestVersion:	$(TESTVERSION)"		>> $(METADATA)
	@echo "Description:	Reports back on the package \
		installation that was done" >> $(METADATA)
	@echo "TestTime:	120m"			>> $(METADATA)
	@echo "Priority:	Manual"			>> $(METADATA)
	@echo "License:		GPL"			>> $(METADATA)

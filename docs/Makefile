# Minimal makefile for Sphinx documentation
#

# You can set these variables from the command line, and also
# from the environment for the first two.
SPHINXOPTS    ?=
SPHINXBUILD   ?= sphinx-build
SOURCEDIR     = source
BUILDDIR      = build
POTSDIR       = pots
LOCALE        ?= zh_CN

# Put it first so that "make" without argument is like "make help".
help:
	@$(SPHINXBUILD) -M help "$(SOURCEDIR)" "$(BUILDDIR)" $(SPHINXOPTS) $(O)

.PHONY: help Makefile

# Catch-all target: route all unknown targets to Sphinx using the new
# "make mode" option.  $(O) is meant as a shortcut for $(SPHINXOPTS).
%: Makefile
	@$(SPHINXBUILD) -M $@ "$(SOURCEDIR)" "$(BUILDDIR)" $(SPHINXOPTS) $(O) -D "language=$(LOCALE)"

.PHONY: pots
pots:
	@rm -rf "$(POTSDIR)"
	@$(SPHINXBUILD) -b gettext -d "$(BUILDDIR)/.doctrees-gettext" "$(SOURCEDIR)" "$(POTSDIR)"

.PHONY: update
update: pots
	sphinx-intl update -p "$(POTSDIR)" -l "$(LOCALE)"

.PHONY: check
check:
	@failed=0; \
	for f in $$(find "locales/$(LOCALE)/LC_MESSAGES" -name '*.po' | sort); do \
		msgfmt --check -o /dev/null "$$f" || failed=1; \
	done; \
	exit $$failed

.PHONY: stat
stat:
	sphinx-intl stat

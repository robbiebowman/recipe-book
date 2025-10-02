TEXDIR := $(CURDIR)
BUILD_DIR := $(TEXDIR)/build
MAIN := main.tex
JOBNAME := my-recipe-book
OUTPUT := $(BUILD_DIR)/$(JOBNAME).pdf
CONTENT := $(wildcard content/*.tex) $(wildcard content/02-recipes/*.tex)

LATEXMK := latexmk
PDFLATEX := pdflatex -interaction=nonstopmode

all: $(OUTPUT)

$(OUTPUT): $(MAIN) preamble.tex metadata.yaml $(CONTENT) | $(BUILD_DIR)
	$(LATEXMK) -pdf -jobname=$(JOBNAME) -pdflatex="$(PDFLATEX)" -outdir=$(BUILD_DIR) $(MAIN)

$(BUILD_DIR):
	@mkdir -p $(BUILD_DIR)

clean:
	$(LATEXMK) -C -outdir=$(BUILD_DIR) -jobname=$(JOBNAME) $(MAIN)
	rm -f $(BUILD_DIR)/main.*

.PHONY: all clean

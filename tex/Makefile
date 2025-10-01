TEXDIR := $(CURDIR)
BUILD_DIR := $(TEXDIR)/build
MAIN := main.tex
OUTPUT := $(BUILD_DIR)/my-recipe-book.pdf

all: $(OUTPUT)

$(OUTPUT): $(MAIN) preamble.tex content/00-titlepage.tex content/01-intro.tex content/99-backmatter.tex metadata.yaml | $(BUILD_DIR)
	latexmk -pdf -pdflatex="pdflatex -interaction=nonstopmode" -outdir=$(BUILD_DIR) $(MAIN)

$(BUILD_DIR):
	@mkdir -p $(BUILD_DIR)

clean:
	latexmk -C -outdir=$(BUILD_DIR)

.PHONY: all clean

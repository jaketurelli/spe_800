MAIN := speSlidesArchitectureTemplates
TEX := $(MAIN).tex
PDF := $(MAIN).pdf
INSTRUCTOR_TEX := $(MAIN)Instructor.tex
INSTRUCTOR_PDF := $(MAIN)Instructor.pdf
CHAPTER_TIKZ := ../TikZ/speIntroduction/speVModel.tex ../TikZ/speIntroduction/speMaintainedSourceComparison.tex ../TikZ/speIntroduction/speArchitectureUpdateFeedback.tex

.PHONY: all instructor clean
all: $(PDF)
$(PDF): $(TEX) beamerThemeSlides.sty speTemplateVersion.tex $(wildcard slides/*.tex) $(wildcard assets/*) $(CHAPTER_TIKZ)
	latexmk -pdf -interaction=nonstopmode -halt-on-error $(TEX)
instructor: $(INSTRUCTOR_PDF)
$(INSTRUCTOR_PDF): $(INSTRUCTOR_TEX) $(TEX) beamerThemeSlides.sty speTemplateVersion.tex $(wildcard slides/*.tex) $(wildcard assets/*) $(CHAPTER_TIKZ)
	latexmk -pdf -interaction=nonstopmode -halt-on-error $(INSTRUCTOR_TEX)
clean:
	latexmk -C $(TEX)
	latexmk -C $(INSTRUCTOR_TEX)

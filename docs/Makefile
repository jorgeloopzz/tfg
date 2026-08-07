compile:
	latexmk -pdf -pvc 00_index.tex

clean: 00_index.tex
	-rm chapters/*.aux
	-mv $< ../
	-rm 00_index*
	-mv ../$< .

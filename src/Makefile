include config.mk

sim: main
	spike --isa=RV32IMAFDC -d $(pk) $<

compile:
	$(CC) -o main main.s

clean:
	rm main

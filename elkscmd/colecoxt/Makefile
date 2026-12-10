# ColecoXT for ELKS: the loader (an ELKS program) with the toolchain of this
# tree (run ". ./env.sh" at the top first). The PC drivers (CXIO.BIN) and the
# video engine (VIDEO.BIN) are written in a88, a small language for the 8088
# kept in the Alci tree (github.com/proxybarrio/alci, alci/tools/a88): with
# A88=<path of a88.py> they are built from pc/ and video/, otherwise the
# copies in prebuilt/ are used. The translator (pipeline.sh) runs on the build
# machine and is not part of this build; games/ holds a free game already
# translated.
#
#   make            colecoxt, CXIO.BIN, VIDEO.BIN
#   make install DESTDIR=<root>    /bin/colecoxt, /lib/colecoxt/*

A88  ?=
CC    = ia16-elf-gcc
CFLAGS = -mcmodel=small -melks-libc -mtune=i8086 -Os -Wall

all: colecoxt pc/CXIO.BIN video/VIDEO.BIN

colecoxt: loader/colecoxt.c
	$(CC) $(CFLAGS) -o $@ $<

ifneq ($(A88),)
pc/CXIO.BIN: pc/cxio.a88 pc/flat.ld
	A88=$(A88) sh pc/build.sh

video/VIDEO.BIN: video/video.a88 video/vhead.S video/gen_tables.py video/vflat.ld
	A88=$(A88) sh video/build.sh
else
pc/CXIO.BIN: prebuilt/CXIO.BIN
	cp $< $@

video/VIDEO.BIN: prebuilt/VIDEO.BIN
	cp $< $@
endif

install: all
	mkdir -p $(DESTDIR)/bin $(DESTDIR)/lib/colecoxt
	cp colecoxt $(DESTDIR)/bin/colecoxt
	cp pc/CXIO.BIN video/VIDEO.BIN games/SPACE.CXT games/SPACE.COL $(DESTDIR)/lib/colecoxt/

clean:
	rm -f colecoxt pc/CXIO.BIN pc/cxio.s pc/cxio.o pc/cxio.elf pc/cxio.lst \
	  video/VIDEO.BIN video/video.s video/video.o video/vhead.o video/video.elf \
	  video/video.lst video/vtables.a88 video/vall.a88

.PHONY: all install clean

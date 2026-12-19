
CROSS_COMPILE ?= aarch64-linux-
CC := $(CROSS_COMPILE)gcc
READELF := $(CROSS_COMPILE)readelf

QEMU ?= qemu-aarch64
SYSROOT ?= /usr/aarch64-linux-gnu/

CFLAGS ?= -O2 -g
WARNINGS := -Wall -Wextra -Wpedantic

TARGET := hello
LIBRARY := libmessage.so

.PHONY: all clean inspect run

all: $(TARGET) $(LIBRARY)

$(TARGET): main.o $(LIBRARY)
	$(CC) $(LDFLAGS) -o $@ main.o -L. -lmessage \
		-Wl,-rpath,'$$ORIGIN' $(LDLIBS)

$(LIBRARY): message.o
	$(CC) $(LDFLAGS) -shared \
		-Wl,-soname,$(LIBRARY) -o $@ $^ $(LDLIBS)

main.o: main.c message.h
	$(CC) $(CPPFLAGS) $(CFLAGS) $(WARNINGS) -c -o $@ $<

message.o: message.c message.h
	$(CC) $(CPPFLAGS) $(CFLAGS) $(WARNINGS) -fPIC -c -o $@ $<

inspect: all
	file $(TARGET) $(LIBRARY)
	$(READELF) -d $(TARGET)

run: all
	@$(QEMU) -L $(SYSROOT) ./$(TARGET)

clean:
	$(RM) $(TARGET) $(LIBRARY) main.o message.o

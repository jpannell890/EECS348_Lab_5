CC = gcc
CFLAGS = -Wall

OBJECTS = report_sales.o
all: prog

prog: $(OBJECTS)
	$(CC) $(CFLAGS) $(OBJECTS) -o prog

%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@
	
clean:
	rm -rf *.o prog
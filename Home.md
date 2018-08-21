Use to build image `abuild` and then use `Makefile`

```Makefile
.PHONY: run

all: run

run:
	docker run --rm -it -v $(shell pwd):/mnt --network host abuild ash
```

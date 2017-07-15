    --page-requisites (-p)
    --force-html (-F)
    --no-directories (-nd)
    --html-extension (-E)
    --convert-links (-k)
    -q -r -l 1 -w 1 --random-wait -I /katalog/podkat
    --no-clobber (-nc) - powtórzone pliki nie będą dublowane jako .1, .2 itd.
    --server-response (-S) show headers
    --timestampings (-N) - nadpisuje, gdy nowsze lub większe
    --continue (-c)    --directory-prefix= (-P - output directory)       -O xxx (output file)
    -e robots=off

- `--header=name:value`
- `--no-check-certificate`
- `-q --quiet` disable progres bar
- `-U,  --user-agent=AGENT` identyfikuje się jako AGENT zamiast Wget/WERSJA.
- `-v --verbose`

## Typical usage

    wget -p -nd -E -k -q -r -l 1 -w 1 --random-wait -nc -N --no-check-certificate

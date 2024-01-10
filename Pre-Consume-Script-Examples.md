This wiki page is a repository of example [pre-consume scripts](https://docs.paperless-ngx.com/advanced_usage/#pre-consume-script) contributed by the community.  As always, you should exercise caution when using a script and make sure you understand the code before using a script from the internet.


## Removing Blank Pages

- :warning: **This script modifies the original file**
- Original source: https://github.com/paperless-ngx/paperless-ngx/discussions/668#discussioncomment-3936343

```bash
#!/usr/bin/env bash
set -e -o pipefail
export LC_ALL=C

THRESHOLD=0.002

#IN="$1"
IN="${DOCUMENT_WORKING_PATH}"

PAGES=$(pdfinfo "${IN}" | grep -a "^Pages:" | tr -dc '0-9')

non_blank() {
for (( i="1"; i<="${PAGES}"; i++ )); do
PERCENT=$(gs -o -  -dFirstPage="${i}" -dLastPage="${i}" -sDEVICE=inkcov "${IN}" | grep CMYK | nawk 'BEGIN { sum=0; } {sum += $1 + $2 + $3 + $4;} END { printf "%.5f\n", sum } ')
    if awk "BEGIN { exit !(${PERCENT} > ${THRESHOLD}) }"; then
        echo "${i}"
    else
        >&2 echo "Color-sum is ${PERCENT}: will remove blank page ${i} of ${IN}"
    fi
done
}

NON_BLANK="$(non_blank)"
NON_BLANK="$(tr '\n' ' ' <<<"${NON_BLANK}")"
NON_BLANK="${NON_BLANK% }"

if [ -n "${NON_BLANK}" ]; then
    NON_BLANK=$(echo "${NON_BLANK}" | tr ' ' ",")
    qpdf "${IN}" --replace-input --pages . "${NON_BLANK}" --
fi
```

## Cleaning with `qpdf`

- :warning: **This script modifies the original file**
- Useful for correcting certain structural issues with PDFs

```bash
#!/usr/bin/env bash

qpdf --replace-input "$DOCUMENT_WORKING_PATH"

```
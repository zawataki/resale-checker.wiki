Welcome to the resale-checker wiki!

## Tips
If you know a resale page URL,
you can check resale info using the URL like below:
```shell
RESALE_URL="https://cloak.pia.jp/resale/item/list?eventCd=..."

while true; do
  date

  if curl -si "$RESALE_URL" | fgrep 'Location: https://cloak.pia.jp/resale'; then
    say -v Flo 'resale found'
  fi

  sleep 5
done
```
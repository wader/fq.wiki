[snippets](snippets)

Extract file from docker image
```sh
docker save repo/image | fq 'grep_by(.name=="filename").data | tobytes' > filename
```


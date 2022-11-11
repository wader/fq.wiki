[snippets](snippets)

Extract file from docker image
```sh
docker save repo/image | fq 'grep_by(.name=="filename").data | tobytes' > filename
```

List files in docker image
```sh
docker save repo/image | fq -r '[(.files[] | select(.name=="manifest.json").data[0].Layers[]) as $l | [.files[] | select(.name==$l).data.files[].name]] | add[] | tostring'
```

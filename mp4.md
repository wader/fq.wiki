Manual decode samples for a track assuming it only has one chunk as samples
```jq
nth(0; .. | select(.type=="trak")?) as $trak | first($trak | .. | select(.type=="stco")?).entries[0] as $stco_off | first($trak | .. | select(.type=="stsz")?) as $stsz | (foreach (if $stsz.sample_size != 0 then (range($stsz.entry_count) | $stsz.sample_size) else $stsz.entries[] end) as $sz ([$stco_off,$stco_off]; [.[1], .[1]+$sz]; .)) as $r | tobytesrange[$r[0]:$r[1]] | aac_frame | select(._error)
```

Debug track drift:

```sh
# checks drift for second track in file (nth(1;...))
# assumes constant 1024 samples per frames (aac) and sample rate 44100
fq -r -o decode_samples=false 'nth(1; grep_by(.type == "stts")) | [foreach (.entries[] | range(.count) as $_ | .delta) as $n (0; .+($n-1024);.)] | . as $d | range(length) | "\((.*1024)/44100): \($d[.]/44100)"' file
```
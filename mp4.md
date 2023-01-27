Summary of mp4 tracks for list of mp4 files
```
$ fq -n -d mp4 -o decode_samples=false '[inputs | {(input_filename): [grep_by(.type=="trak") | {s: (grep_by(.type=="mdhd") | .duration / .time_scale), comp: (grep_by(.type=="hdlr").component_subtype)}]}] | add' *.mp4
{
  "a.mp4": [
    {
      "comp": "soun",
      "s": 2.1
    },
    {
      "comp": "vide",
      "s": 3.1
    }
  ],
...
``` 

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

PTS from stts/ctts:

```sh
$ fq -o decode_samples=false 'limit(10; (grep_by(.type=="ctts") | [.entries[] | range(.sample_count) as $_ | .sample_offset]) as $ctts | (grep_by(.type=="stts") | [foreach (.entries[] | range(.count) as $_ | .delta) as $i (0;.+$i;.)]) as $stts | range($stts | length) as $i | $stts[$i]+$ctts[$i] - ($stts[0]+$ctts[0]) )' file.mp4
```

fmp4 duration:
```
grep_by(.type=="mdhd").time_scale as $scale | [grep_by(.type=="moof") | grep_by(.type=="tfhd").default_sample_duration as $d | grep_by(.type=="trun").samples[] | .sample_duration // $d] | add / $scale
```

find mp4s with no ctts box but has a sps with frame reorder > 0
```
fq -o decode_samples=false '((first(grep_by(.type=="ctts")) | true) // false) as $has_ctts | (first(grep_by(has("max_num_reorder_frames")).max_num_reorder_frames) // null) as $reorder | if $has_ctts == false and $reorder > 0 then {filename: input_filename, $has_ctts, $reorder} else empty end' *.mp4
```
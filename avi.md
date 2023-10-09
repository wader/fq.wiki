```jq
# Usage:
# Put this code in avi.jq
# -L . tells fq to look for include file in the correct diretory
# 'include "avi"; ..." include avi.jq
#
# $ fq -o decode_samples=false -L . 'include "avi"; [avi_non_keyframes] | length' file.avi
# 123

# find streams using predicate f on the stream header chunks (strh)
# outputs {stream_nr: <stream index number>, strh: <strh chunk>}
def avi_streams(f):
  ( [ .chunks[0]
    | grep_by(.id == "strh")
    ]
  | to_entries[] as {$key, $value}
  | $value
  | select(f)
  | { stream_nr: $key
    , strh: $value
    }
  );
# outputs all streams
def avi_track: avi_streams(true);

# outputs each sample index for avi_streams(f)
# also takes care of choosing ix (> 2gb etc) index or idx1
# filter using predicate ix_f for ix index
# filter using predicate idx1_f for idx1 index
def avi_streams_indexes(f; ix_f; idx1_f):
  ( avi_streams(f) as {$stream_nr, $strh}
  | if (.streams[$stream_nr] | has("indexes")) then
      ( .streams[$stream_nr].indexes[].index[]
      | select(ix_f)
      )
    else
      ( first(.chunks[] | select(.id == "idx1"))
      | .indexes[]
      | select(.stream_nr == $stream_nr)
      | select(idx1_f)
      )
    end
  );

# output non-keyframe for video stream
def avi_non_keyframes:
  avi_streams_indexes(
    .type == "vids"; # stream predicate
    .key_frame == false; # ix predicate
    .flags.key_frame == false # idx1 predicate
  );

```
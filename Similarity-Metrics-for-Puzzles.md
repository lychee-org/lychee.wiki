# Tagging System
We created a system of tags for each puzzle - each tag is hierarchical with several *layers*, and subsequent layers show metadata about previous layers. For example, "fork:n" is a tag for knight forks; "pin:pinPreventsAttack:b" is a bishop pin that prevents the opponent from attacking one of your pieces. This hierarchy roughly encodes the relevance of information (the first layer is most relevant, and the last is least relevant. Each tag is associated with a certain move in the puzzle, except for some tags that are related to the puzzle overall. The tags within each move are space-separated, and the moves are separated with a single forward-slash ('/'), to produce a full tag string. Tags associated with the puzzle overall are placed, after a slash, at the end of the string. 

For example, puzzle "00008" is tagged as "hangingPiece/defensiveMove:n//crushing long", which says that there is a hanging piece taken on the first move, a knight defensive move on the second, an empty third move, and overall game tags "crushing" (game cp difference > 600) and long (because the puzzle is 3 moves). This represents the following data structures in functional pseudocode.

```hs
Tag :: List[str]
MoveTagList :: List[Tag]
OverallPuzzleTag :: List[Tag]
MoveListTags :: List[MoveTagList]
PuzzleTag :: Tuple[MoveListTags, OverallPuzzleTag]
```

# Hierarchical similarity metric
To build up our hierarchical similarity metric, we build up several similarity metrics on smaller parts of the data structures first, before building up several similarity metrics between PuzzleTags.

## Distance between tags
Given two Tags (`List[str]`), which we call `tagA` and `tagB`, we compute the distance between them as:
```hs
distance :: (Tag, Tag) => float
distance(tagA, tagB) = 
  case length(tagA) == 0 and length(tagB) == 0:
    0
  case tagA[0] == tagB[0]:
    distance(tagA[1:], tagB[1:]) / 2
  case otherwise:
    1
```
We arbitrarily define each subtag layer to be half as important as the subtag layer above it. We defined layer importance as exponentially decreasing as we felt the following behaviour was justified:
Take a list of tags `listTagsA`, such that `listTagsA` has `n > 0` tags and each tag has a depth of `n + 1`. Create `listTagsB` by, for each tag at index `i` of `listTagsA`, mutating subtag at layer `i + 1`, and create `listTagsC` by mutating the first layer of the first subtag of `listTagsA`. We expect, with the sum of tag distances between corresponding elements, `listTagsB` to be closer to `listTagsA` than `listTagsC`, as it matches all the top layer tags. In other words, the distance of a single change at the top layer should be worth more than the sum of changes at each of the lower layers.

## Distance between two lists of tags
This could be between two MoveTagLists or two OverallPuzzleTags. This metric is based on the Levenstein distance metric between strings. We need to make sure they are sorted lexicographically, however, as the order of tags within any list does not matter.
```hs
distance :: (List[Tag], List[Tag]) => float
distance(listTagA, listTagB) = distance'(sort(listTagA), sort(listTagB))

distance' :: (List[Tag], List[Tag]) => float
distance'(listTagA, listTagB) =
  case length(listTagA) == 0 or length(listTagB) == 0:
    max(length(listTagA), length(listTagB))
  case listTagA[0] == listTagB[0]:
    distance'(listTagA[1:], listTagB[1:])
  case otherwise:
    min(
      distance(listTagA[0], listTagB[0]) + distance'(listTagA[1:], listTagB[1:]),
      1 + distance'(listTagA[1:], listTagB),
      1 + distance'(listTagA, listTagB[1:])
    )
```

## Move-based distance between two MoveListTags
This is also based on the edit distance. The goal of this distance is to compare puzzles based on the order of their moves, and what kind of moves each of them is.
```hs
distance :: (MoveListTags, MoveListTags) => float
distance(movelisttagsA, movelisttagsB) =
  case length(movelisttagsA) == 0 or length(movelisttagsB) == 0:
    max(length(movelisttagsA), length(movelisttagsB))
  case movelisttagsA[0] == movelisttagsB[0]:
    distance'(movelisttagsA[1:], movelisttagsB[1:])
  case otherwise:
    min(
      distance(movelisttagsA[0], movelisttagsB[0]) + distance'(listTagA[1:], movelisttagsB[1:]),
      length(movelisttagsA[0]) + distance'(movelisttagsA[1:], movelisttagsB),
      length(movelisttagsB[0]) + distance'(movelisttagsA, movelisttagsB[1:])
    )
```

## Unordered distance between two PuzzleTags
The goal of this distance metric is to quantify how close two puzzles are by tags. We flatten all the tags into a single tag list, and the compare them.
```hs
flattenPuzzleTag :: PuzzleTag => OverallPuzzleTag
flattenPuzzleTag(puzzleTags) = [flatten(movetags) for movetags in puzzleTags] ++ overallPuzzleTags

unorderedDistance :: (PuzzleTag, PuzzleTag) => float
unorderedDistance(a, b) = distance(flattenPuzzleTag(a), flattenPuzzleTag(b))
```

## Overall distance between two PuzzleTags
We add the unordered distance between two puzzle tags and the move-based distance between two MoveListTags to produce a metric that does penalise for if the moves are out of order, but acknowledges if they have the same tags.
```hs
distance :: (PuzzleTag, PuzzleTag) => float
distance(a, b) = unorderedDistance(a, b) + distance(a.first, b.first)
```
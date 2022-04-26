# UniLiveViewerの仕様  
工事中...  
## Upper Limit
| Field summons | Quest 1 | Quest 2 |
| :-: | :-: | :-: |
| CRS Stage | 2 | 3 |
| KAGURA Stage | 2 | 2 |
| Viewer Scene | 4 | 5 |

| Load | Quest 1 | Quest 2 |
| :-: | :-: | :-: |
| .vrm | 15 | 15 |
| .vmd | No | No |
| .mp3 / .wav | 10 | 10 |

※Note that the application may become unstable if there is insufficient memory


## LookAt Support Status
| Motion / Model_Eye mechanism | FBX_UV | FBX_Bone | FBX_Blendshape | VRM_UV | VRM_Bone | VRM_Blendshape |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| .anime / Head | △ | △ | △ | △ | △ | △ |
| .anime / Eye | 〇 | △ | 〇 | × | 〇 | 〇 |
| .vmd / Head | × | × | × | × | × | × |
| .vmd / Eye | 〇 | × | 〇 | × | 〇 | 〇 |

〇 = Yes、△ = Only during playback 、× = Not yet / Impossible  

.anime・・・Preset dance  
.vmd・・・Load dance  
FBX_UV・・・UnityChan / CandyRockStar / UnityChanSD  
FBX_Bone・・・UnityChanSSU / UnityChanKAGURA  
FBX_BlendShape・・・VketChan / VketChan-Furisode  
VRM・・・I won't know until I check with Unity + UniVRM.

## Material Support Status

## Other Support  
Item Attachment Point(No restrictions)・・・Head、Chest、Hand_R、Hand_L、Spine   
Attach item to hand・・・No current grip animation for .vmd  
Model scaling・・・0.25～5.00倍  
Audio speed・・・0.0～3.0倍  
VMD Offset・・・0～20/s(0～1200/f)  

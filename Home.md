# UniLiveViewer Specifications  
This application was created with Universal Render Pipeline. (hereinafter referred to as URP)  
URP is still incomplete and in a transitional phase, and some features do not work properly or are not supported.   
We hope you understand that this is an experimental application.  

The following specifications are subject to change at any time.   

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
Currently VRM(UniVRM) does not support URP.  
It can be load in, but conversion will be abnormal.  
(opacification, metallicization, black-norification, abnormal display order, etc... sometimes it works)  
Therefore, we minimize the anomalies by providing custom shaders on the application side and making our own replacements, but please forgive the slight change in appearance.   

※This specification is tentative.  
| Built-in Render Pipeline | Universal Render Pipeline(UniLiveViewer) |  | Supported Parameter | Notes on Rendering Mode |
| :-: | :-: | - | :-: | :-: |
| Standard | Simple Standard | ・・・ | Cull mode、Albedo、Emission | "Fade" and "Transparent" fall back to "Cut off" |
| VRM/Mtoon | Simple MToon | ・・・ | Cull mode、MainTex、ShadeTex、Emission | "Fade" and "Transparent" fall back to "Cut off" |

Considering the load on the application, semi-transparency is not available at this time.  
If the display is not correct, please adjust the cut off slider from the preset edit screen.  

## Other  
Model scaling・・・0.25～20.00倍  
Audio speed・・・0.0～3.0倍  
VMD Offset・・・0～20/s(0～1200/f)  
Item Attachment Point(No restrictions)・・・Head、Chest、Hand_R、Hand_L、Spine   
Attach item to hand・・・No current grip animation for .vmd  
Controller Vibration・・・VRMSpringBone in VRM is responsive.(FBX using Magica Cloth is still unknown)  
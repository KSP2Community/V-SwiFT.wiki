V-SwiFT is a mod for part switching, it allows you to create variants of your parts using Patch Manager patches

An example patch to add a variant is like the following:
```scss
@use "VSwift:*";
:parts #KLSS_water_tank_2v_1x2 {
    @include part-switch() {
        +Pipes {
            +No {
                +TransformActivator {
                    Transforms: [];
                }
            }
            +Yes {
                +TransformActivator {
                    Transforms: [
                        Pipes,
                        "Sub Hatch"
                    ];
                }
            }
        }
        +Crossbars {
            +No {
                +TransformActivator {
                    Transforms: [];
                }
            }
            +Yes {
                +TransformActivator {
                    Transforms: [
                        "Cross Armature"
                    ];
                }
            }
        }
        +Texture {
            +Good {
            }
            +Bad {
                +MaterialSwapper {
                    Swaps: {
                        KLSS_water_tank_2v_1x2: "addressables://KLSSBad"
                    };
                }
            }
        }
    }
}
```

For example purposes with the transform activations, this is a part set up in unity for those transform activations, note how a lot of them are disabled by default
![image](https://github.com/KSP2Community/V-SwiFT/assets/10365484/a683b9b9-16f3-4133-af78-6f96845d92ec)

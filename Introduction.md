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
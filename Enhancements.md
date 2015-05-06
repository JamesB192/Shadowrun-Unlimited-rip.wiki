# Enhancements

A list of thing people have requested but mostly not implemented themselves.

* Waypoint highlighting in more places
* more mission variety
* Advancable Hirelings
* permanently explored maps
* more detailed cash flow statements
* more plot

***
# insert trigger

the basic premise here is that the team shadow-runners is teleported to the map object with the tag insert_ABC where ABC is the value of s.Travel and then the camera should teleport to playerCharacter0

as a result of changing the insert from plethora of triggers with hard coded magic numbers include a reduction in the number of triggers processed on map and the fact that if the entire contents of the map are moved in the editor the insert points move with the map rather than having to be individually re-targeted.
 
### example map node for insert trigger
```oddl
props {
  name: "system_invisible_nonsolidProp"
  gridPoint {
    x: 7
    y: 0
    z: -57
  }
  orientation: ORIENTATION_S
  GeneralTags: "insert_1"
  GeneralTags: "insert_2"
  GeneralTags: "insert_3"
  displayName: "drop Warehouse"
  idRef {
    id: "55452c1d646632741f00424b"
  }
  lod: 0
}
```

### not properly functional insert trigger
```oddl
triggers {
  name: "init_insert"
  events {
    ops {
      functionName: "On Map Start"
    }
  }
  conditions {
  }
  actions {
    ops {
      functionName: "Teleport Actor"
      args {
        call_value {
          functionName: "All Actors on Team"
          args {
            call_value {
              functionName: "Get Preset Value (string)"
              args {
                string_value: "FactionList"
              }
              args {
                int_value: 0
              }
            }
          }
          args {
            call_value {
              functionName: "Get Preset Value (int)"
              args {
                string_value: "AllOrAny"
              }
              args {
                int_value: 0
              }
            }
          }
          args {
            call_value {
              functionName: "Get Map Item (SceneDimension)"
              args {
                string_value: "Default"
              }
            }
          }
        }
      }
      args {
        call_value {
          functionName: "Current Location of Prop"
          args {
            call_value {
              functionName: "Nearest Tagged Prop to Prop"
              args {
                call_value {
                  functionName: "Tag From String"
                  args {
                    call_value {
                      functionName: "Append (string)"
                      args {
                        call_value {
                          functionName: "Convert (int) to (string)"
                          args {
                            call_value {
                              functionName: "Get Story Variable (int)"
                              args {
                                string_value: "51f15c62336331d02c00440e"
                              }
                              args {
                                string_value: "Travel"
                              }
                            }
                          }
                        }
                      }
                      args {
                        string_value: "insert_"
                      }
                    }
                  }
                }
              }
              args {
                call_value {
                  functionName: "Get Map Item (Prop)"
                  args {
                    string_value: "533697b83363313044004e4e"
                  }
                }
              }
            }
          }
        }
      }
      args {
        call_value {
          functionName: "Get Preset Value (int)"
          args {
            string_value: "FacingDirection"
          }
          args {
            int_value: 0
          }
        }
      }
      args {
        call_value {
          functionName: "Get Preset Value (int)"
          args {
            string_value: "TeleportMethod"
          }
          args {
            int_value: 0
          }
        }
      }
    }
    ops {
      functionName: "Teleport Camera To Actor"
      args {
        call_value {
          functionName: "Get Map Item (Player)"
          args {
            int_value: 0
          }
        }
      }
    }
  }
  isActive: true
  idRef {
    id: "55452abd646632741f00424a"
  }
  elseActions {
  }
  is_oneshot: false
}
```
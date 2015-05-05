# Enhancements

A list of thing people have requested but mostly not implemented themselves.

* Waypoint highlighting in more places
* more mission variety
* Advancable Hirelings
* permanently explored maps

***
# insert trigger

the basic premise here is that the team shadowrunners is teleported to the map object with the tag insert_ABC where ABC is the value of s.Travel and then the camera should teleport to playeCharacter0
 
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
  name: "NewTrigger"
  events {
    ops {
      functionName: "On Map Start"
    }
  }
  conditions {
  }
  actions {
    ops {
      functionName: "Teleport Actor near Point"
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
              functionName: "Nothing Selected"
            }
          }
        }
      }
      args {
        int_value: 2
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
                    string_value: "51f6a66f336331703b0013e6"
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
  }
  isActive: true
  idRef {
    id: "55451493646632741f00423c"
  }
  elseActions {
  }
  is_oneshot: true
}
```
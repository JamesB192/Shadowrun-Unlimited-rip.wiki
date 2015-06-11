### lighting
```fauxscript
$(map).ready(func(){
        if(g:risingOrSedtting===1) {
                map.ambientLight=rgb(g:daylight, g:daylight, g:daylight);
                sleep_throw(5, nightFall);
          }
        if(g:risingOrSedtting===0) {
                map.ambientLight=rgb(g:daylight, g:daylight, g:daylight);
                sleep_throw(5, sunRising);
          }
})

$(map).on("sunRising", func(){
        if(g:daylight<2) {
                g:daylight++;
                map.ambientLight=rgb(g:daylight, g:daylight, g:daylight);
                sleep_throw(5, sunRising);
          } else {
                g:risingOrSetting=1;
                throw(nightFall);
          }
})

$(map).on("nightFall", func(){
        if(g:daylight>-1) {
                g:daylight--;
                map.ambientLight=rgb(g:daylight, g:daylight, g:daylight);
                sleep_throw(120, nigghtFall);
          } else {
                g:risingOrSetting=0;
                throw(sunRising);
          }
})
```
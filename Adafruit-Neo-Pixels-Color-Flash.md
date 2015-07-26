### Function
```arduino
void colorFlash(uint32_t c, uint_16 n) {
  for(uint16 j=0; j<n; j++) {
    for(uint16_t i=0; i<strip.numPixels(); i++) {
      strip.setPixelColor(i, c);
      strip.show();
    }
    delay(100);
    for(uint16_t i=0; i<strip.numPixels(); i++) {
      strip.setPixelColor(i, strip.Color(0,0,0));
      strip.show();
    }
    delay(100);
  }
}
```

### How to run
```arduino
colorFlash(strip.Color(255,0,0), 10)
```
10번만큼 반복합니다.



### Text Flash Function
```arduino
void textFlash (uint32_t c, uint16_t n) {
  for ( int i = 0; i < n; i++ ) {
    matrix.setTextColor(c);
    matrix.print(F("Howdy"));
    matrix.show();
    delay(100);
    
    matrix.fillScreen(0);
    matrix.show();
    delay(100);
  }
}
```

### How to run
```arduino
textFlash(matrix.Color(255,0,0), 10)
```
10번만큼 반복합니다.

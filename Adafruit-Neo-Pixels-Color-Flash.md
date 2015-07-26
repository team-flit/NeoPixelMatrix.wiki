### function
```arduino
void colorFlash(uint32_t c, uint_32, n) {
  for(uint32_t j=0; j<n; j++) {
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

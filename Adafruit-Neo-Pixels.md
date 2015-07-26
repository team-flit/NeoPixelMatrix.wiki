```arduino
void colorFlash(uint32_t c, uint_32, n) {
  for(uint32_t j=0; j<n; j++) {
    for(uint16_t i=0; i<strip.numPixels(); i++) {
      strip.setPixelColor(i, c);
      strip.show();
    }
    delay(100)
    for(uint16_t i=0; i<strip.numPixels(); i++) {
      strip.setPixelColor(i, stripColors(0,0,0));
      strip.show();
    }
  }
  delay(100);
}
```
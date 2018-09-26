Movidius with Raspberry Pi

# Settings

参考: [電源面の強化を行わないと電圧降下でリブートを重ねてしまっています。以下の設定を行った方が良いかと思います。](https://www.amazon.co.jp/gp/customer-reviews/R11KXJS9Y4L9WR/ref=cm_cr_dp_d_rvw_ttl?ie=UTF8&ASIN=B074PRCJKH)

```
/boot/config.txt

safe_mode_gpio=4
max_usb_current=1
```

# Link

- Movidius with Raspberry Pi
  - https://karaage.hatenadiary.jp/entry/2018/05/23/073000
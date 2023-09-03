According to the iOS decompilation, Nyan Pack's choreography has 3 camera effects:
* doCameraFlipRotating()
* doCameraFlipVertical()
* doCameraInvertCrazy()

This is the code for those functions:
```
void __cdecl -[SeaScene doCameraFlipVertical:](struct SeaScene *self, SEL a2, float _R2)
{
  __asm
  {
    VMOV.F32        D16, #8.0
    VMOV            D17, R2, R2
    VMUL.F32        D0, D17, D16
  }
  LOBYTE(self->camFlipTimer_) = 1;
  __asm { VSTR            S0, [R2] }
  LODWORD(self->camFlipDuration_) = 0;
  *(_DWORD *)&self->camFlippingVertical_ = 1;
  __asm { VMOV            D0, D0 }
}
```

```
void __cdecl -[SeaScene doCameraFlipRotating:](struct SeaScene *self, SEL a2, float _R2)
{
  __asm
  {
    VMOV.F32        D16, #8.0
    VMOV            D17, R2, R2
    VMUL.F32        D0, D17, D16
  }
  LOBYTE(self->camFlipDirection_) = 1;
  __asm { VSTR            S0, [R1] }
  LODWORD(self->camFlipDuration_) = 0;
  __asm { VMOV            D0, D0 }
}
```

```
void __cdecl -[SeaScene doCameraInvertCrazy](struct SeaScene *self, SEL a2)
{
  struct SeaScene *v2;

  v2 = self;
  LOBYTE(self->camLeftRightShakeProgressRate_) = 1;
  objc_msgSend(self->foreground, "setVisible:", 1);
  objc_msgSend(v2->foreground, "setColor:", 0xFFFFFF);
  objc_msgSend(v2->foreground, "setTextureRect:", 0, 0x40000000, 1065353216, 1145044992);
  objc_msgSend(v2->foreground, "setScaleX:", *(_DWORD *)&v2->paused_);
  __asm { VLDR            S0, =768.0 }
  _R0 = (int)&v2->winSizeWidth_;
  __asm
  {
    VLDR            S2, [R0]
    VDIV.F32        S0, S2, S0
    VMOV            R2, S0
  }
  j__objc_msgSend((int)v2->foreground, (int)"setScaleY:");
}
```
And this is the camera update function:

```
void __cdecl -[SeaScene updateCamera:](struct SeaScene *self, SEL a2, float _R2)
{
  struct SeaScene *v8; 
  void *v66; 
  const char *v67; 
  void *v82; 
  char **v88; 
  const char *v95; 
  struct SeaScene *v96; 
  const char *v98; 
  struct SeaScene *v99; 
  signed int v102; 
  struct Foreground *v103; 
  unsigned __int8 v104; 
  int v105; 
  int v110; 
  int v111; 
  int v112; 

  _R4 = (unsigned int)(&v112 - 6) & 0xFFFFFFF0;
  __asm
  {
    VST1.64         {D8-D9}, [R4@128]
    VSTR            D10, [R4,#0x10]
  }
  v8 = self;
  __asm { VMOV            D8, R2, R2 }
  if ( *(_DWORD *)&self->camFlippingRotating_ >= 1 )
  {
    _R0 = (char *)&self->camTimeBetweenShakes_;
    _R1 = (int)&v8->camNumShakes_;
    __asm
    {
      VLDR            S0, [R0]
      VADD.F32        D0, D0, D8
      VSTR            S0, [R0]
      VLDR            S0, [R1]
      VLDR            S2, [R0]
      VCMPE.F32       S2, S0
      VMRS            APSR_nzcv, FPSCR
      VMOV            D0, D0
    }
    if ( !((unsigned __int8)(_NF ^ _VF) | _ZF) )
    {
      __asm
      {
        VSUB.F32        D0, D1, D0
        VSTR            S0, [R0]
        VMOV            D0, D0
      }
      objc_msgSend(v8, "doCameraShake:duration:", *(_DWORD *)&v8->camShaking_, v8->camShakeMagnitude_);
      --*(_DWORD *)&v8->camFlippingRotating_;
    }
  }
  if ( LOBYTE(v8->winSizeHeight_) )
  {
    _R0 = (int)&v8->camDrunkY_;
    HIDWORD(_R0) = (char *)v8 + 664;
    __asm
    {
      VLDR            S0, [R0]
      VADD.F32        D0, D0, D8
      VSTR            S0, [R0]
      VLDR            S2, [R1]
      VLDR            S0, [R0]
      VMUL.F32        D1, D0, D1
    }
    _R2 = (int)&v8->camDrunkX_;
    __asm
    {
      VCVT.F64.F32    D16, S2
      VMOV            R0, R1, D16
      VLDR            S2, [R2]
      VMUL.F32        D0, D0, D1
      VCVT.F64.F32    D9, S0
      VMOV            D0, D0
    }
    _R0 = COERCE_UNSIGNED_INT64(cos(_R0));
    __asm { VMOV            D16, R0, R2 }
    HIDWORD(_R0) = &OBJC_IVAR___SeaScene_camDrunkStrength_;
    __asm { VMOV            R3, R1, D9 }
    _R6 = (int)&v8->camDrunk_;
    __asm
    {
      VLDR            S0, [R6]
      VCVT.F64.F32    D10, S0
      VMUL.F64        D9, D16, D10
    }
    LODWORD(_R0) = _R3;
    _R0 = COERCE_UNSIGNED_INT64(sin(_R0));
    __asm
    {
      VMOV            D17, R0, R1
      VMUL.F64        D17, D10, D17
    }
    _R2 = (int)&v8->winSizeWidth_;
    _R3 = (int)&v8->paused_;
    __asm
    {
      VLDR            S2, [R3]
      VMOV.F32        D16, #0.5
      VLDR            S0, [R2]
      VCVT.F64.F32    D18, S2
      VCVT.F64.F32    D19, S0
      VMUL.F64        D18, D18, D9
      VMUL.F64        D17, D19, D17
      VMUL.F32        D0, D0, D16
      VMUL.F32        D1, D1, D16
      VCVT.F64.F32    D19, S0
      VCVT.F64.F32    D16, S2
      VADD.F64        D16, D16, D18
      VADD.F64        D17, D19, D17
      VCVT.F32.F64    S0, D16
      VCVT.F32.F64    S2, D17
      VMOV            R2, S0
      VMOV            R3, S2
    }
    objc_msgSend(v8, "setPosition:", _R2, _R3);
  }
  if ( LOBYTE(v8->camDrunkTimer_) )
  {
    _R3 = (int)&v8->camLeftRightShaking_;
    _R1 = (int)&v8->camLeftRightShakeProgressMax_;
    __asm
    {
      VLDR            S0, [R3]
      VLDR            S2, [R1]
    }
    _R6 = (int)&v8->camLeftRightShakeProgress_;
    __asm
    {
      VMUL.F32        D16, D1, D8
      VADD.F32        D0, D16, D0
      VSTR            S0, [R3]
      VLDR            S2, [R6]
      VLDR            S0, [R3]
      VCMPE.F32       S0, S2
      VMRS            APSR_nzcv, FPSCR
      VMOV            D0, D0
    }
    if ( _NF )
    {
      __asm
      {
        VSTR            S2, [R3]
        VLDR            S0, [R1]
        VNEG.F32        D0, D0
        VSTR            S0, [R1]
      }
      _R3 = (int)&v8->camLeftRightShaking_;
      __asm
      {
        VLDR            S0, [R3]
        VMOV            D0, D0
      }
    }
    _R3 = (int)&v8->camLeftRightShakeProgressMin_;
    __asm
    {
      VLDR            S2, [R3]
      VCMPE.F32       S0, S2
      VMRS            APSR_nzcv, FPSCR
    }
    if ( !((unsigned __int8)(_NF ^ _VF) | _ZF) )
    {
      __asm
      {
        VSTR            S2, [R2]
        VLDR            S0, [R1]
        VNEG.F32        D0, D0
        VSTR            S0, [R1]
      }
      _R0 = (int)&v8->camLeftRightShaking_;
      __asm
      {
        VLDR            S0, [R0]
        VMOV            D0, D0
      }
    }
    __asm { VMOV.F32        D16, #0.5 }
    _R0 = (int)&v8->winSizeWidth_;
    _R1 = (int)&v8->paused_;
    __asm
    {
      VLDR            S2, [R0]
      VLDR            S4, [R1]
      VMUL.F32        D1, D1, D16
      VMUL.F32        D17, D2, D16
      VADD.F32        D0, D17, D0
      VMOV            R3, S2
      VMOV            R2, S0
    }
    objc_msgSend(v8, "setPosition:", _R2, _R3);
  }
  if ( LOBYTE(v8->camTimeBetweenTimer_) )
  {
    _R1 = (int)&v8->camShakeDuration_;
    _R2 = (int)&v8->camShakeMagnitude_;
    __asm
    {
      VLDR            S0, [R1]
      VADD.F32        D0, D0, D8
      VSTR            S0, [R1]
      VLDR            S0, [R2]
      VLDR            S2, [R1]
      VCMPE.F32       S2, S0
      VMRS            APSR_nzcv, FPSCR
      VMOV            D0, D0
    }
    if ( (unsigned __int8)(_NF ^ _VF) | _ZF )
    {
      __asm { VDIV.F32        S18, S2, S0 }
      _R0 = (int)&v8->camShaking_;
      __asm
      {
        VMUL.F32        D0, D9, D9
        VMOV.F64        D17, #1.0
        VCVT.F64.F32    D16, S0
        VSUB.F64        D16, D17, D16
        VLDR            S0, [R0]
        VCVT.F64.F32    D17, S0
        VMUL.F64        D16, D17, D16
        VCVT.F32.F64    S20, D16
      }
      _R5 = sub_6B34(-1, 1);
      _R0 = sub_6B34(-1, 1);
      __asm
      {
        VMOV            D17, R0, R0
        VMOV            D16, R5, R5
        VCVT.F32.S32    D17, D17
        VCVT.F32.S32    D16, D16
        VMUL.F32        D1, D16, D10
        VMUL.F32        D0, D10, D17
        VSTR            S2, [R5]
        VSTR            S0, [R5,#4]
        VMOV            D0, D0
      }
      if ( _ZF )
      {
        v111 = 0;
        v110 = 0;
      }
      else
      {
        objc_msgSend_stret(&v110, (const char *)v8, "position");
      }
      _R0 = v8->camShakeTimer_;
      _R1 = v8->camShakeOffset_.var0;
      __asm
      {
        VLDR            S2, [SP,#0x20+var_18]
        VLDR            S0, [SP,#0x20+var_14]
        VMOV            D17, R0, R0
        VMOV            D16, R1, R1
        VADD.F32        D1, D1, D17
        VADD.F32        D0, D0, D16
        VMOV            R2, S2
        VMOV            R3, S0
      }
      objc_msgSend(v8, "setPosition:", _R2, _R3);
      if ( !LOBYTE(v8->camRotationMax_) )
      {
        __asm
        {
          VCVT.F64.F32    D16, S18
          VLDR            D17, =0.1
          VMUL.F64        D16, D16, D17
          VLDR            D17, =0.9
          VADD.F64        D16, D16, D17
          VCVT.F32.F64    S0, D16
          VMOV            R2, S0
        }
        objc_msgSend(v8, "setScale:", _R2);
      }
    }
    else
    {
      LOBYTE(v8->camTimeBetweenTimer_) = 0;
      objc_msgSend(v8, "setScale:", 1065353216);
      __asm { VMOV.F32        D16, #0.5 }
      _R0 = (int)&v8->winSizeWidth_;
      _R1 = (int)&v8->paused_;
      __asm
      {
        VLDR            S0, [R0]
        VLDR            S2, [R1]
        VMUL.F32        D0, D0, D16
        VMUL.F32        D1, D1, D16
        VMOV            R3, S0
        VMOV            R2, S2
      }
      objc_msgSend(v8, "setPosition:", _R2, _R3);
    }
  }
  if ( LOBYTE(v8->camShakeOffset_.var1) )
  {
    _R5 = (int)&v8->camRotating_;
    __asm
    {
      VLDR            S0, [R5]
      VMUL.F32        D9, D0, D8
    }
    _R0 = objc_msgSend(v8, "rotation");
    __asm
    {
      VMOV            D16, R0, R0
      VADD.F32        D0, D9, D16
      VMOV            R2, S0
    }
    objc_msgSend(v8, "setRotation:", _R2);
    _R0 = objc_msgSend(v8, "rotation");
    __asm { VMOV            D1, R0, R0 }
    _R0 = (int)&v8->camRotationMin_;
    __asm
    {
      VLDR            S0, [R0]
      VCMPE.F32       S2, S0
      VMRS            APSR_nzcv, FPSCR
    }
    if ( !((unsigned __int8)(_NF ^ _VF) | _ZF) )
    {
      __asm { VMOV            R2, S0 }
      objc_msgSend(v8, "setRotation:", _R2);
      __asm
      {
        VLDR            S0, [R5]
        VNEG.F32        D0, D0
        VSTR            S0, [R5]
        VMOV            D0, D0
      }
    }
    _R0 = objc_msgSend(v8, "rotation");
    __asm { VMOV            D1, R0, R0 }
    _R0 = (int)&v8->camRotationRate_;
    __asm
    {
      VLDR            S0, [R0]
      VCMPE.F32       S2, S0
      VMRS            APSR_nzcv, FPSCR
    }
    if ( _NF )
    {
      __asm { VMOV            R2, S0 }
      objc_msgSend(v8, "setRotation:", _R2);
      __asm
      {
        VLDR            S0, [R5]
        VNEG.F32        D0, D0
        VSTR            S0, [R5]
        VMOV            D0, D0
      }
    }
  }
  if ( LOBYTE(v8->camRotationMax_) )
  {
    _R0 = objc_msgSend(v8, "scaleX");
    __asm { VMOV            D10, R0, R0 }
    _R5 = (int)&v8->camScaling_;
    __asm
    {
      VLDR            S0, [R5]
      VMUL.F32        D9, D0, D8
    }
    _R0 = objc_msgSend(v8, "scaleX");
    __asm
    {
      VMOV            D16, R0, R0
      VCMPE.F32       S20, #0.0
      VMRS            APSR_nzcv, FPSCR
    }
    if ( (unsigned __int8)(_NF ^ _VF) | _ZF )
    {
      __asm
      {
        VSUB.F32        D0, D16, D9
        VMOV            R2, S0
      }
      objc_msgSend(v8, "setScaleX:", _R2);
      _R0 = objc_msgSend(v8, "scaleX");
      __asm { VMOV            D1, R0, R0 }
      _R1 = (int)&v8->camScaleMin_;
      __asm
      {
        VLDR            S0, [R1]
        VNEG.F32        D0, D0
        VCMPE.F32       S2, S0
        VMRS            APSR_nzcv, FPSCR
      }
      if ( _NF )
      {
        __asm { VMOV            R2, S0 }
        objc_msgSend(v8, "setScaleX:", _R2);
        __asm
        {
          VLDR            S0, [R5]
          VNEG.F32        D0, D0
          VSTR            S0, [R5]
          VMOV            D0, D0
        }
      }
      _R0 = objc_msgSend(v8, "scaleX");
      __asm { VMOV            D1, R0, R0 }
      _R1 = (int)&v8->camScaleRate_;
      __asm
      {
        VLDR            S0, [R1]
        VNEG.F32        D0, D0
        VCMPE.F32       S2, S0
        VMRS            APSR_nzcv, FPSCR
      }
      if ( !((unsigned __int8)(_NF ^ _VF) | _ZF) )
      {
        __asm { VMOV            R2, S0 }
        objc_msgSend(v8, "setScaleX:", _R2);
        __asm
        {
          VLDR            S0, [R5]
          VNEG.F32        D0, D0
          VSTR            S0, [R5]
          VMOV            D0, D0
        }
      }
      v66 = (void *)((unsigned int)objc_msgSend(v8, "scaleX") ^ 0x80000000);
      v67 = "setScaleY:";
    }
    else
    {
      __asm
      {
        VADD.F32        D0, D9, D16
        VMOV            R2, S0
      }
      objc_msgSend(v8, "setScaleX:", _R2);
      _R0 = objc_msgSend(v8, "scaleX");
      __asm { VMOV            D1, R0, R0 }
      _R0 = (int)&v8->camScaleMin_;
      __asm
      {
        VLDR            S0, [R0]
        VCMPE.F32       S2, S0
        VMRS            APSR_nzcv, FPSCR
      }
      if ( !((unsigned __int8)(_NF ^ _VF) | _ZF) )
      {
        __asm { VMOV            R2, S0 }
        objc_msgSend(v8, "setScaleX:", _R2);
        __asm
        {
          VLDR            S0, [R5]
          VNEG.F32        D0, D0
          VSTR            S0, [R5]
          VMOV            D0, D0
        }
      }
      _R0 = objc_msgSend(v8, "scaleX");
      __asm { VMOV            D1, R0, R0 }
      _R0 = (int)&v8->camScaleRate_;
      __asm
      {
        VLDR            S0, [R0]
        VCMPE.F32       S2, S0
        VMRS            APSR_nzcv, FPSCR
      }
      if ( _NF )
      {
        __asm { VMOV            R2, S0 }
        objc_msgSend(v8, "setScaleX:", _R2);
        __asm
        {
          VLDR            S0, [R5]
          VNEG.F32        D0, D0
          VSTR            S0, [R5]
          VMOV            D0, D0
        }
      }
      v66 = objc_msgSend(v8, "scaleX");
      v67 = "setScaleY:";
    }
    objc_msgSend(v8, v67, v66);
  }
  if ( LOBYTE(v8->camScaleMax_) )
  {
    _R3 = (int)&v8->camColoring_;
    _R0 = (int)&v8->camColorHue_;
    __asm
    {
      VLDR            S0, [R3]
      VLDR            S2, [R0]
    }
    _R6 = (int)&v8->camColorRate_;
    __asm
    {
      VMUL.F32        D16, D1, D8
      VADD.F32        D0, D16, D0
      VSTR            S0, [R3]
      VLDR            S2, [R6]
      VLDR            S0, [R3]
      VCMPE.F32       S0, S2
      VMRS            APSR_nzcv, FPSCR
      VMOV            D0, D0
    }
    if ( _NF )
    {
      __asm
      {
        VSTR            S2, [R3]
        VLDR            S0, [R0]
        VNEG.F32        D0, D0
        VSTR            S0, [R0]
      }
      _R2 = (int)&v8->camColoring_;
      __asm
      {
        VLDR            S0, [R2]
        VMOV            D0, D0
      }
    }
    _R2 = (int)&v8->camColorMin_;
    __asm
    {
      VLDR            S2, [R2]
      VCMPE.F32       S0, S2
      VMRS            APSR_nzcv, FPSCR
    }
    if ( !((unsigned __int8)(_NF ^ _VF) | _ZF) )
    {
      __asm
      {
        VSTR            S2, [R1]
        VLDR            S0, [R0]
        VNEG.F32        D0, D0
        VSTR            S0, [R0]
        VMOV            D0, D0
      }
    }
    objc_msgSend(v8, "recolor");
  }
  if ( BYTE1(v8->camLeftRightShakeProgressRate_) )
  {
    _R0 = (int)&v8->camFlipDuration_;
    _R1 = (int)&v8->camInvertCrazy_;
    __asm
    {
      VLDR            S0, [R0]
      VADD.F32        D0, D0, D8
      VSTR            S0, [R0]
      VLDR            S0, [R1]
      VLDR            S2, [R0]
      VCMPE.F32       S2, S0
      VMRS            APSR_nzcv, FPSCR
      VMOV            D0, D0
    }
    if ( !((unsigned __int8)(_NF ^ _VF) | _ZF) )
    {
      __asm
      {
        VSUB.F32        D0, D1, D0
        VSTR            S0, [R0]
        VMOV            D0, D0
      }
      v82 = objc_msgSend(v8, "scaleX");
      objc_msgSend(v8, "setScaleX:", (unsigned int)v82 ^ 0x80000000);
    }
  }
  if ( LOBYTE(v8->camFlipTimer_) )
  {
    _R6 = (int)&v8->camFlipDuration_;
    __asm
    {
      VLDR            S0, [R6]
      VADD.F32        D0, D0, D8
    }
    _R5 = (int)&v8->camInvertCrazy_;
    __asm
    {
      VMOV.F64        D8, #0.125
      VSTR            S0, [R6]
      VLDR            S0, [R5]
      VCVT.F64.F32    D16, S0
      VMUL.F64        D16, D16, D8
    }
    _R0 = *(_DWORD *)&v8->camFlippingVertical_;
    __asm
    {
      VLDR            S0, [R6]
      VCVT.F64.F32    D17, S0
      VCMPE.F64       D17, D16
    }
    if ( _ZF )
    {
      __asm { VMRS            APSR_nzcv, FPSCR }
      if ( _NF )
      {
        _R1 = 2 * _R0;
        __asm
        {
          VMOV            D17, R1, R1
          VCVT.F32.S32    D17, D17
          VMUL.F32        D0, D0, D17
          VCVT.F64.F32    D17, S0
          VDIV.F64        D16, D17, D16
          VMOV            D0, R0, R0
          VCVT.F64.S32    D17, S0
          VSUB.F64        D16, D17, D16
          VCVT.F32.F64    S0, D16
          VMOV            R2, S0
        }
      }
      else
      {
        _R0 = -_R0;
        __asm
        {
          VMOV            D16, R0, R0
          VCVT.F32.S32    D0, D16
          VMOV            R2, S0
        }
      }
      v88 = &selRef_setScaleY_;
    }
    else
    {
      __asm { VMRS            APSR_nzcv, FPSCR }
      if ( !_NF )
      {
        _R0 = -_R0;
        __asm
        {
          VMOV            D16, R0, R0
          VCVT.F32.S32    D0, D16
          VMOV            R2, S0
        }
        objc_msgSend(v8, "setScaleY:", _R2);
        _R2 = 0;
        v95 = "setRotation:";
        v96 = v8;
        goto LABEL_69;
      }
      _R1 = 2 * _R0;
      __asm
      {
        VMOV            D17, R1, R1
        VCVT.F32.S32    D17, D17
        VMUL.F32        D0, D0, D17
        VCVT.F64.F32    D17, S0
        VDIV.F64        D16, D17, D16
        VMOV            D0, R0, R0
        VCVT.F64.S32    D17, S0
        VSUB.F64        D16, D17, D16
        VCVT.F32.F64    S0, D16
        VMOV            R2, S0
      }
      objc_msgSend(v8, "setScaleY:", _R2);
      __asm
      {
        VLDR            S0, [R5]
        VLDR            S2, [R6]
        VCVT.F64.F32    D16, S0
      }
      v88 = &selRef_setRotation_;
      __asm
      {
        VLDR            S0, =360.0
        VMUL.F64        D16, D16, D8
        VMUL.F32        D0, D1, D0
        VCVT.F64.F32    D17, S0
        VDIV.F64        D16, D17, D16
        VCVT.F32.F64    S0, D16
        VMOV            R2, S0
      }
    }
    v95 = *v88;
    v96 = v8;
LABEL_69:
    objc_msgSend(v96, v95, _R2);
    __asm
    {
      VLDR            S0, [R5]
      VLDR            S2, [R6]
      VCMPE.F32       S2, S0
      VMRS            APSR_nzcv, FPSCR
    }
    if ( !((unsigned __int8)(_NF ^ _VF) | _ZF) )
    {
      __asm
      {
        VSUB.F32        D0, D1, D0
        VSTR            S0, [R6]
        VMOV            D0, D0
      }
      _R0 = objc_msgSend(v8, "scaleY");
      __asm { VMOV            D0, R0, R0 }
      v102 = -1;
      __asm
      {
        VCMPE.F32       S0, #0.0
        VMRS            APSR_nzcv, FPSCR
      }
      if ( !((unsigned __int8)(_NF ^ _VF) | _ZF) )
        v102 = 1;
      *(_DWORD *)&v8->camFlippingVertical_ = v102;
    }
    goto LABEL_73;
  }
  if ( LOBYTE(v8->camFlipDirection_) )
  {
    __asm { VMOV.F64        D17, #0.125 }
    _R5 = (int)&v8->camFlipDuration_;
    __asm
    {
      VLDR            S0, [R5]
      VADD.F32        D0, D0, D8
    }
    _R6 = (int)&v8->camInvertCrazy_;
    __asm
    {
      VSTR            S0, [R5]
      VLDR            S0, [R6]
      VCVT.F64.F32    D16, S0
      VMUL.F64        D16, D16, D17
      VLDR            S0, [R5]
      VCVT.F64.F32    D17, S0
      VCMPE.F64       D17, D16
      VMRS            APSR_nzcv, FPSCR
      VMOV            D0, D0
    }
    if ( _NF )
    {
      __asm
      {
        VLDR            S2, =360.0
        VMUL.F32        D0, D0, D1
      }
      v98 = "setRotation:";
      v99 = v8;
      __asm
      {
        VCVT.F64.F32    D17, S0
        VDIV.F64        D16, D17, D16
        VCVT.F32.F64    S0, D16
        VMOV            R2, S0
      }
    }
    else
    {
      _R2 = 0;
      v98 = "setRotation:";
      v99 = v8;
    }
    objc_msgSend(v99, v98, _R2);
    __asm
    {
      VLDR            S0, [R6]
      VLDR            S2, [R5]
      VCMPE.F32       S2, S0
      VMRS            APSR_nzcv, FPSCR
    }
    if ( !((unsigned __int8)(_NF ^ _VF) | _ZF) )
    {
      __asm
      {
        VSUBGT.F32      D0, D1, D0
        VSTRGT          S0, [R5]
      }
    }
    __asm { VMOV            D0, D0 }
  }
LABEL_73:
  if ( LOBYTE(v8->camLeftRightShakeProgressRate_) )
  {
    v103 = v8->foreground;
    v104 = sub_6B34(128, 255);
    v105 = v104 | ((unsigned __int8)sub_6B34(128, 255) << 8);
    _R0 = sub_6B34(128, 255) << 16;
    __asm { UXTB16.W        R0, R0 }
    objc_msgSend(v103, "setColor:", v105 | _R0);
  }
  _R4 = &v112;
  __asm
  {
    VLD1.64         {D8-D9}, [R4@128]
    VLDR            D10, [R4,#0x10]
  }
}
```
The rainbow effect is called in the choreography as
```
objc_msgSend(v4->background, "setTunnelEffect:normalColor:bColor:wColor:", 7, 1, 0, 1);
```

Which then triggers Tunnel.setTunnelEffect()
```
void __cdecl -[Tunnel setTunnelEffect:normalColor:bColor:wColor:](struct Tunnel *self, SEL a2, int a3, int a4, int a5, int a6)
{
  self->color_ = a4;
  self->normalColor_ = a5;
  self->bColor_ = a6;
  LODWORD(self->accelerometerInput_) = a3;
  LODWORD(self->t) = 0;
  j__objc_msgSend(*(_DWORD *)&self->super.isTouchEnabled_, (int)"setVisible:");
}
```

And the effects happen in Tunnel.updateStuff()
```
void __cdecl -[Tunnel updateStuff:background:bpm:menu:loadingNode:stage:](struct Tunnel *self, SEL a2, float a3, id a4, float a5, id a6, id a7, int a8)
{
  struct Tunnel *v13; // r4@1
  struct TunnelBatch *v21; // r8@3
  int v22; // r5@3
  int v24; // r6@3
  struct Cat *v25; // ST0C_4@3
  void *v27; // r0@11
  int v28; // r11@11
  int v30; // r2@13
  void *v31; // r0@16
  const char *v32; // r1@19
  int v39; // r1@33
  void *v40; // r5@38
  char v41; // r0@38
  signed int v42; // r2@38
  signed int v43; // r2@43
  const char *v44; // r1@43
  void *v45; // r0@43
  signed int v46; // r2@44
  const char *v47; // r1@44
  void *v48; // r0@44
  id v51; // [sp+30h] [bp-28h]@1
  int v52; // [sp+34h] [bp-24h]@3
  int v53; // [sp+38h] [bp-20h]@20
  int v54; // [sp+3Ch] [bp-1Ch]@21
  char v55; // [sp+40h] [bp-18h]@54

  _R4 = (unsigned int)&v51 & 0xFFFFFFF0;
  __asm { VST1.64         {D8-D9}, [R4@128] }
  v51 = a4;
  v13 = self;
  _R5 = a3;
  objc_msgSend(a7, "setNone");
  __asm
  {
    VMOV            D8, R5, R5
    VMOV            R10, S16
  }
  _R1 = (int)&v13->score_;
  _R0 = (int)&v13->lineWidth_;
  __asm
  {
    VLDR            S0, [R1]
    VADD.F32        D16, D0, D0
    VLDR            S0, [R0]
    VMUL.F32        D16, D16, D8
    VADD.F32        D0, D0, D16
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
      VSUBGT.F32      D0, D1, D0
      VSTRGT          S0, [R0]
    }
  }
  _R9 = (int)&v13->t2;
  _R5 = (int)&v13->numVertices_;
  __asm { VLDR            S0, [R5] }
  _R6 = (int)&v13->width_;
  __asm
  {
    VLDR            S2, [R6]
    VCVT.F32.S32    D1, D1
    VLDR            S4, [R9]
    VSTR            S4, [SP,#0x58+var_48]
    VSTR            S2, [SP,#0x58+var_54]
    VSTR            S0, [SP,#0x58+var_58]
    VMOV            D0, D0
  }
  objc_msgSend(
    *(void **)&v13->super.isTouchEnabled_,
    "update:vertices:width:height:symbolPositions:symbolIndexes:tunnelVelocity:",
    _R10,
    &v13->minHeight_);
  v21 = v13->tunnelBatch_;
  v22 = BYTE1(v13->winSizeHeight_);
  _R0 = (int)&v13->touchControlled_;
  v24 = LOBYTE(v13->winSizeHeight_);
  __asm { VLDR            S18, [R0] }
  objc_msgSend(v13, "isOn");
  v52 = 228;
  v25 = v13->cat_;
  __asm
  {
    VSTR            S18, [SP,#0x58+var_54]
    VMOV            D0, D0
  }
  if ( objc_msgSend(
         v21,
         "updateWithDt:andControlScheme:andInputTouch:andInputGyro:andTunnelOn:andScore:",
         _R10,
         v24,
         v22) == (void *)1 )
    objc_msgSend(v13, "turnOn");
  if ( LOBYTE(v13->laser_[4]) )
  {
    objc_msgSend(*(void **)&v13->hasReset_, "update:", _R10);
    objc_msgSend(v13->laser_[0], "update:", _R10);
    objc_msgSend(v13->laser_[1], "update:", _R10);
    objc_msgSend(v13->laser_[2], "update:", _R10);
    objc_msgSend(v13->laser_[3], "update:", _R10);
  }
  objc_msgSend(*(void **)&v13->super.super.NSObject_opaque[v52], "update:", _R10);
  _R8 = (int)&v13->t;
  __asm
  {
    VLDR            S0, [R8]
    VADD.F32        D0, D0, D8
    VSTR            S0, [R8]
    VMOV            D0, D0
  }
  if ( !objc_msgSend(v13, "isOn") && !objc_msgSend(v13->tunnelBatch_, "isDead") && !LOBYTE(v13->maxSlope_) )
  {
    objc_msgSend(v13, "reset");
    LOBYTE(v13->maxSlope_) = 1;
  }
  v27 = objc_msgSend(v13, "isOn");
  v28 = v52;
  if ( v27 == (void *)1 )
  {
    LOBYTE(v13->maxSlope_) = 0;
    objc_msgSend(v13, "collides:stage:", v51, a8);
    _R2 = (int)&v13->rainbowOffset_;
    __asm
    {
      VLDR            S0, [R2]
      VADD.F32        D0, D0, D8
      VSTR            S0, [R2]
      VMOV.F32        D0, #1.0
      VLDR            S2, [R2]
      VCMPE.F32       S2, S0
      VMRS            APSR_nzcv, FPSCR
      VMOV            D0, D0
    }
    if ( !((unsigned __int8)(_NF ^ _VF) | _ZF) )
    {
      v30 = LODWORD(v13->width_);
      if ( v30 > v13->height_ )
        LODWORD(v13->width_) = v30 - 1;
      LODWORD(v13->rainbowOffset_) = 0;
    }
    objc_msgSend(v13, "shift:", _R10);
    v31 = objc_msgSend(&OBJC_CLASS___GlobalSingleton, "sharedInstance");
    if ( !objc_msgSend(v31, "getUnlockedSea")
      && !objc_msgSend(a6, "getStage")
      && (signed int)objc_msgSend(*(void **)&v13->super.super.NSObject_opaque[v28], "getScore") >= 30001 )
    {
      objc_msgSend(*(void **)&v13->super.super.NSObject_opaque[v28], "endLiteMode:", LOBYTE(v13->winSizeHeight_));
      LODWORD(v13->t2) = 0;
      objc_msgSend(v13->tunnelBatch_, "kill");
      v32 = (const char *)v13->tunnelBatch_;
      if ( v32 )
      {
        objc_msgSend_stret(&v53, v32, "getSpritePosition");
      }
      else
      {
        v54 = 0;
        v53 = 0;
      }
      objc_msgSend(v51, "doCatExplosion:", v53, v54);
      objc_msgSend(a6, "changeGameState:loadingNode:", 7, a7);
    }
  }
  __asm { VLDR            S0, [R7,#arg_0] }
  switch ( LODWORD(v13->accelerometerInput_) )
  {
    case 0:
      v13->effect_ = v13->color_;
      break;
    case 1:
      __asm { VLDR            S2, [R8]; jumptable 00004302 case 1 }
      goto LABEL_32;
    case 2:
      _R2 = 715827883;
      _R1 = v13->rainbowColors_[5] + 1;
      __asm { SMMUL.W         R3, R1, R2 }
      v13->rainbowColors_[5] = _R1 - 6 * (_R3 + (_R3 >> 31));
      v13->effect_ = *(&v13->wColor_ + v13->rainbowColors_[5]);
      break;
    case 3:
      __asm
      {
        VLDR            S2, [R8]; jumptable 00004302 case 3
        VCMPE.F32       S2, S0
        VMRS            APSR_nzcv, FPSCR
      }
      if ( (unsigned __int8)(_NF ^ _VF) | _ZF )
        break;
      _R2 = 715827883;
      _R1 = v13->rainbowColors_[5] + 1;
      __asm { SMMUL.W         R3, R1, R2 }
      v13->rainbowColors_[5] = _R1 - 6 * (_R3 + (_R3 >> 31));
      v13->effect_ = *(&v13->wColor_ + v13->rainbowColors_[5]);
      goto LABEL_36;
    case 4:
      __asm { VMOV.F32        D16, #0.5; jumptable 00004302 case 4 }
      goto LABEL_31;
    case 5:
      __asm { VMOV.F32        D16, #0.25; jumptable 00004302 case 5 }
LABEL_31:
      __asm
      {
        VLDR            S2, [R8]
        VMUL.F32        D0, D0, D16
      }
LABEL_32:
      __asm
      {
        VCMPE.F32       S2, S0
        VMRS            APSR_nzcv, FPSCR
      }
      if ( !((unsigned __int8)(_NF ^ _VF) | _ZF) )
      {
        v39 = v13->bColor_;
        if ( v13->effect_ == v39 )
          v39 = v13->normalColor_;
        v13->effect_ = v39;
LABEL_36:
        LODWORD(v13->t) = 0;
      }
      break;
    case 6:
      __asm
      {
        VLDR            S2, [R8]; jumptable 00004302 case 6
        VCMPE.F32       S2, S0
        VMRS            APSR_nzcv, FPSCR
      }
      if ( !((unsigned __int8)(_NF ^ _VF) | _ZF) )
      {
        v40 = *(void **)&v13->super.isTouchEnabled_;
        v41 = (unsigned int)objc_msgSend(*(void **)&v13->super.isTouchEnabled_, "visible");
        v42 = 0;
        if ( !v41 )
          v42 = 1;
        objc_msgSend(v40, "setVisible:", v42);
        LODWORD(v13->t) = 0;
      }
      break;
    case 7:
      v13->effect_ = 8;
      break;
    default:
      break;
  }
  switch ( v13->effect_ )
  {
    case 0:
      objc_msgSend(*(void **)&v13->super.isTouchEnabled_, "setTunnelColor:", 0);
      v43 = 0;
      v44 = "setColorTo:";
      v45 = *(void **)&v13->super.super.NSObject_opaque[v28];
      goto LABEL_53;
    case 1:
      v46 = 0xFFFFFF;
      v47 = "setTunnelColor:";
      v48 = *(void **)&v13->super.isTouchEnabled_;
      goto LABEL_52;
    case 2:
      objc_msgSend(*(void **)&v13->super.isTouchEnabled_, "setTunnelColor:", 255);
      v43 = 255;
      v44 = "setColorTo:";
      v45 = *(void **)&v13->super.super.NSObject_opaque[v28];
      goto LABEL_53;
    case 3:
      objc_msgSend(*(void **)&v13->super.isTouchEnabled_, "setTunnelColor:", 42495);
      v43 = 42495;
      v44 = "setColorTo:";
      v45 = *(void **)&v13->super.super.NSObject_opaque[v28];
      goto LABEL_53;
    case 4:
      objc_msgSend(*(void **)&v13->super.isTouchEnabled_, "setTunnelColor:", 0xFFFF);
      v43 = 0xFFFF;
      v44 = "setColorTo:";
      v45 = *(void **)&v13->super.super.NSObject_opaque[v28];
      goto LABEL_53;
    case 5:
      objc_msgSend(*(void **)&v13->super.isTouchEnabled_, "setTunnelColor:", 0x8000);
      v43 = 0x8000;
      v44 = "setColorTo:";
      v45 = *(void **)&v13->super.super.NSObject_opaque[v28];
      goto LABEL_53;
    case 6:
      objc_msgSend(*(void **)&v13->super.isTouchEnabled_, "setTunnelColor:", 16711680);
      v43 = 16711680;
      v44 = "setColorTo:";
      v45 = *(void **)&v13->super.super.NSObject_opaque[v28];
      goto LABEL_53;
    case 7:
      objc_msgSend(*(void **)&v13->super.isTouchEnabled_, "setTunnelColor:", 15631086);
      v43 = 15631086;
      v44 = "setColorTo:";
      v45 = *(void **)&v13->super.super.NSObject_opaque[v28];
      goto LABEL_53;
    case 8:
      v47 = "setTunnelColorWithOffset:";
      v46 = v13->lineWidth_;
      v48 = *(void **)&v13->super.isTouchEnabled_;
LABEL_52:
      objc_msgSend(v48, v47, v46);
      v43 = 0xFFFFFF;
      v44 = "setColorTo:";
      v45 = *(void **)&v13->super.super.NSObject_opaque[v28];
LABEL_53:
      objc_msgSend(v45, v44, v43);
      break;
    default:
      break;
  }
  _R4 = &v55;
  __asm { VLD1.64         {D8-D9}, [R4@128] }
}
```
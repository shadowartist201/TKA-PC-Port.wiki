According to the iOS decompilation, these are the classes and functions we're dealing with:

***
ClapperManager
* init() //likely a constructor
* void update(float var) //float var might be GameTime
* void turnOn()
* void turnOff()

Clapper
* init() 
* void update(float var)
* void reset()

LetterManager
* init()
* update(float var)
* turnOn()
* turnOff()

***
And this is the decomp code for each class (note that many floats need to be converted to IEEE 754 to get the proper value):

***
// ClapperManager - (id)init

```
id __cdecl -[ClapperManager init](struct ClapperManager *self, SEL a2)
{
  void *v2; 
  const char *v3; 
  int v13; 
  int v14; 
  struct ClapperManager *v15; 
  void *v16; 

  v15 = self;
  v16 = &OBJC_CLASS___ClapperManager;
  v2 = objc_msgSendSuper2(&v15, "init");
  if ( v2 )
  {
    v3 = (const char *)objc_msgSend(&OBJC_CLASS___CCDirector, "sharedDirector");
    if ( v3 )
    {
      objc_msgSend_stret(&v13, v3, "winSize");
    }
    else
    {
      v14 = 0;
      v13 = 0;
    }
    *((_DWORD *)v2 + 59) = objc_msgSend(
                             &OBJC_CLASS___Clapper,
                             "spriteWithBatchNode:rect:",
                             v2,
                             0,
                             0,
                             1126825984,
                             1131872256);
    objc_msgSend(v2, "addChild:");
    *((_DWORD *)v2 + 60) = objc_msgSend(
                             &OBJC_CLASS___Clapper,
                             "spriteWithBatchNode:rect:",
                             v2,
                             0,
                             0,
                             1126825984,
                             1131872256);
    objc_msgSend(v2, "addChild:");
    __asm
    {
      VMOV.F32        D16, #0.3125
      VLDR            S2, [SP,#0x3C+var_30]
      VMOV.F32        D8, #0.5
      VLDR            S0, [SP,#0x3C+var_2C]
      VMUL.F32        D1, D1, D16
      VMUL.F32        D0, D0, D8
      VMOV            R2, S2
      VMOV            R3, S0
    }
    objc_msgSend(*((void **)v2 + 59), "setPosition:", _R2, _R3);
    __asm
    {
      VMOV.F32        D16, #0.6875
      VLDR            S2, [SP,#0x3C+var_30]
      VLDR            S0, [SP,#0x3C+var_2C]
      VMUL.F32        D1, D1, D16
      VMUL.F32        D0, D0, D8
      VMOV            R2, S2
      VMOV            R3, S0
    }
    objc_msgSend(*((void **)v2 + 60), "setPosition:", _R2, _R3);
  }
  return (id)v2;
}
```
// ClapperManager - (void)update:(float) 

```
void __cdecl -[ClapperManager update:](struct ClapperManager *self, SEL a2, float a3)
{
  struct ClapperManager *v3;

  v3 = self;
  _R5 = a3;
  if ( (unsigned int)objc_msgSend(self, "visible") & 0xFF )
  {
    __asm
    {
      VMOV            D0, R5, R5
      VMOV            R8, S0
    }
    objc_msgSend(v3->super.descendants_, "update:", _R8);
    j__objc_msgSend((int)v3->clappers_[0], (int)"update:");
  }
}
```
// ClapperManager - (void)turnOn

```
void __cdecl -[ClapperManager turnOn](struct ClapperManager *self, SEL a2)
{
  struct ClapperManager *v2;

  v2 = self;
  objc_msgSend(self, "setVisible:", 1);
  objc_msgSend(v2->super.descendants_, "reset");
  j__objc_msgSend((int)v2->clappers_[0], (int)"reset");
}
```
// ClapperManager - (void)turnOff

```
void __cdecl -[ClapperManager turnOff](struct ClapperManager *self, SEL a2)
{
  j__objc_msgSend((int)self, (int)"setVisible:");
}
```

***
// Clapper - (id)init

```
id __cdecl -[Clapper init](struct Clapper *self, SEL a2)
{
  void *v2; 
  const char *v3; 
  int v10; 
  int v11; 
  float v13; 
  int v14; 
  struct Clapper *v15; 
  void *v16; 

  v15 = self;
  v16 = &OBJC_CLASS___Clapper;
  v2 = objc_msgSendSuper2(&v15, "init");
  if ( v2 )
  {
    v3 = (const char *)objc_msgSend(&OBJC_CLASS___CCDirector, "sharedDirector");
    if ( v3 )
    {
      objc_msgSend_stret(&v13, v3, "winSize");
      __asm { VLDR            S0, =600.0 }
      _R0 = dword_366E0;
      __asm
      {
        VLDR            S2, [SP,#0x14+var_14]
        VCMPE.F32       S2, S0
        VMRS            APSR_nzcv, FPSCR
      }
      if ( _NF )
        _R0 = &dword_366E0[1];
      __asm { VLDR            S0, [R0] }
    }
    else
    {
      __asm { VMOV.F32        D0, #0.5 }
      v14 = 0;
      v13 = 0.0;
    }
    __asm { VMOV            R2, S0 }
    objc_msgSend(v2, "setScale:", _R2);
    *((_DWORD *)v2 + 106) = 0;
    v10 = (int)v2 + 424;
    *(_DWORD *)(v10 + 4) = 0;
    *(_DWORD *)(v10 + 8) = 1126825984;
    *(_DWORD *)(v10 + 12) = 1131872256;
    *((_DWORD *)v2 + 110) = 0;
    *((_DWORD *)v2 + 111) = 1057734386;
    v11 = (int)v2 + 444;
    *(_DWORD *)(v11 + 4) = 1034147594;
    *(_DWORD *)(v11 + 8) = 1034147594;
    *(_DWORD *)(v11 + 12) = 1034147594;
    *(_DWORD *)(v11 + 16) = 1034147594;
    *(_DWORD *)(v11 + 20) = 1057734386;
    *((_DWORD *)v2 + 117) = 6;
    *((_DWORD *)v2 + 118) = 0;
  }
  return (id)v2;
}
```
// Clapper - (void)update:(float) 

```
void __cdecl -[Clapper update:](struct Clapper *self, SEL a2, float _R2)
{
  struct Clapper *v3; 

  v3 = self;
  __asm { VMOV            D16, R2, R2 }
  _R0 = (char *)&self->frameRect_.var1.var1;
  __asm
  {
    VLDR            S0, [R0]
    VADD.F32        D0, D0, D16
    VSTR            S0, [R0]
    VLDR            S0, [R0]
  }
  _R1 = (int)(&v3->frameTimer_ + v3->numFrames_);
  __asm
  {
    VLDR            S2, [R1]
    VCMPE.F32       S0, S2
    VMRS            APSR_nzcv, FPSCR
    VMOV            D0, D0
  }
  if ( !((unsigned __int8)(_NF ^ _VF) | _ZF) )
  {
    __asm
    {
      VSUB.F32        D0, D0, D1
      VSTR            S0, [R0]
      VMOV            D0, D0
    }
    v3->numFrames_ = (v3->numFrames_ + 1) % SLODWORD(v3->frameTimes_[5]);
    _R1 = (int)&v3->numFrames_;
    __asm { VLDR            S6, [R1] }
    _R0 = (int)&v3->super.updateMethod;
    __asm
    {
      VCVT.F32.S32    D16, D3
      VLDR            S2, [R0,#8]
      VLDR            S4, [R0]
      VLDR            S0, [R0,#0xC]
      VMUL.F32        D16, D1, D16
      VSTR            S2, [SP,#0x10+var_10]
      VSTR            S0, [SP,#0x10+var_C]
      VADD.F32        D2, D2, D16
      VMOV            R2, S4
      VMOV            D0, D0
    }
    objc_msgSend(v3, "setTextureRect:", _R2, v3->frameRect_.var0.var0);
  }
}
```
// Clapper - (void)reset

```
void __cdecl -[Clapper reset](struct Clapper *self, SEL a2)
{
  LODWORD(self->frameRect_.var1.var1) = 0;
  self->numFrames_ = 0;
  objc_msgSend(
    self,
    "setTextureRect:",
    self->super.updateMethod,
    self->frameRect_.var0.var0,
    *(_QWORD *)&self->frameRect_.var0.var1);
}
```

***
// LetterManager - (id)init

```
id __cdecl -[LetterManager init](struct LetterManager *self, SEL a2)
{
  struct objc_object *v7; 
  const char *v8; 
  int v9; 
  signed int v10; 
  void **v11; 
  void **v12; 
  signed int v13; 
  int v14; 
  int v15; 
  int v16; 
  int v17; 
  int v18; 
  u_int32_t v19; 
  u_int32_t v20; 
  u_int32_t v24; 
  u_int32_t v25; 
  void *v31; 
  int v32; 
  int v33; 
  void *v34; 
  int *v36; 
  id result; 
  int v40; 
  struct objc_object *v41; 
  int v42; 
  int v43; 
  struct LetterManager *v44; 
  void *v45; 
  char v46; 

  _R4 = (unsigned int)&v42 & 0xFFFFFFF0;
  __asm { VST1.64         {D8-D9}, [R4@128] }
  v44 = self;
  v45 = &OBJC_CLASS___LetterManager;
  v7 = (struct objc_object *)objc_msgSendSuper2(&v44, "init");
  if ( v7 )
  {
    v8 = (const char *)objc_msgSend(&OBJC_CLASS___CCDirector, "sharedDirector");
    if ( v8 )
    {
      objc_msgSend_stret(&v42, v8, "winSize");
      __asm { VLDR            S0, [SP,#0x48+var_28] }
    }
    else
    {
      __asm { VMOV.I32        D0, #0 }
      v43 = 0;
      *(float *)&v42 = 0.0;
    }
    v9 = 0;
    v40 = (int)&v7[179];
    __asm
    {
      VSTR            S0, [R0]
      VLDR            S0, [SP,#0x48+var_24]
      VSTR            S0, [R1]
    }
    v41 = v7;
    v10 = 1112014848;
    v11 = &classRef_CCSprite;
    __asm { VMOV            D0, D0 }
    do
    {
      v12 = v11;
      v13 = v10;
      v7[v9++ + 59].isa = objc_msgSend(*v11, "spriteWithBatchNode:rect:", v7, 0, 0, 1107296256, v10);
      v10 = v13;
      v11 = v12;
    }
    while ( v9 != 20 );
    v14 = 0;
    do
      v7[v14++ + 79].isa = objc_msgSend(*v12, "spriteWithBatchNode:rect:", v7, 1107296256, 0, 1107296256, v13);
    while ( v14 != 10 );
    v15 = 0;
    do
      v7[v15++ + 89].isa = objc_msgSend(*v12, "spriteWithBatchNode:rect:", v7, 1115684864, 0, 1107296256, v13);
    while ( v15 != 10 );
    __asm { VMOV.F32        D8, #3.0 }
    v16 = (int)&v7[99];
    v17 = (int)&v7[59];
    v18 = 0;
    __asm { VLDR            S18, =600.0 }
    do
    {
      v19 = sub_6B34(0, 2);
      __asm { VLDR            S0, [SP,#0x48+var_28] }
      v20 = v19;
      __asm
      {
        VADD.F32        D1, D0, D0
        VDIV.F32        S0, S0, S16
        VDIV.F32        S2, S2, S16
        VMOV            R0, S0
        VMOV            R1, S2
      }
      _R5 = sub_6AF4(_R0, _R1);
      v24 = sub_6B34(0, 2);
      __asm { VLDR            S0, [SP,#0x48+var_24] }
      v25 = v24;
      __asm
      {
        VADD.F32        D1, D0, D0
        VDIV.F32        S0, S0, S16
        VDIV.F32        S2, S2, S16
        VMOV            R0, S0
        VMOV            R1, S2
      }
      _R0 = sub_6AF4(_R0, _R1);
      _R1 = 1 - 2 * v20;
      __asm
      {
        VMOV            D18, R5, R5
        VMOV            D16, R1, R1
      }
      _R1 = 1 - 2 * v25;
      __asm
      {
        VCVT.F32.S32    D16, D16
        VMOV            D17, R1, R1
        VMUL.F32        D0, D16, D18
        VCVT.F32.S32    D16, D17
        VMOV            D17, R0, R0
        VMUL.F32        D1, D16, D17
        VSTR            S0, [R11]
        VSTR            S2, [R11,#4]
      }
      v31 = *(void **)(v17 + 4 * v18);
      __asm { VMOV            D0, D0 }
      v32 = sub_6AF4(0, v42);
      v33 = sub_6AF4(0, v43);
      v34 = v31;
      v7 = v41;
      objc_msgSend(v34, "setPosition:", v32, v33);
      _R0 = v40;
      v36 = &dword_36AF0;
      __asm
      {
        VLDR            S0, [R0]
        VCMPE.F32       S0, S18
        VMRS            APSR_nzcv, FPSCR
      }
      if ( _NF )
        v36 = &dword_36AF4;
      objc_msgSend(*(void **)(v17 + 4 * v18), "setScale:", *v36);
      objc_msgSend(v41, "addChild:", *(_DWORD *)(v17 + 4 * v18++));
      v16 += 8;
    }
    while ( v18 != 40 );
  }
  _R4 = &v46;
  result = v7;
  __asm { VLD1.64         {D8-D9}, [R4@128] }
  return result;
}
```
// LetterManager - (void)update:(float) 

```
void __cdecl -[LetterManager update:](struct LetterManager *self, SEL a2, float a3)
{
  struct LetterManager *v8; 
  int v10; 
  int v11; 
  int v12; 
  void *v13; 
  void *v18; 
  const char *v23; 
  float v27; 
  int v31; 
  int v32; 
  int v33; 
  int v34; 
  int v35; 
  int v36; 
  int v37; 
  int v38; 
  char v39; 

  _R4 = (unsigned int)&v33 & 0xFFFFFFF0;
  __asm
  {
    VST1.64         {D8-D9}, [R4@128]
    VSTR            D10, [R4,#0x10]
  }
  v8 = self;
  _R4 = a3;
  if ( (unsigned int)objc_msgSend(self, "visible") & 0xFF )
  {
    __asm
    {
      VMOV            D8, R4, R4
      VMOV.I32        D9, #0
    }
    v10 = (int)&v8->super.descendants_;
    v11 = (int)&v8->letters_[39];
    v12 = 0;
    v32 = (int)&v8->winSizeWidth_;
    v31 = (int)&v8->letterVelocities_[39].var1;
    do
    {
      v13 = *(void **)(v10 + 4 * v12);
      if ( v13 )
      {
        objc_msgSend_stret(&v37, *(const char **)(v10 + 4 * v12), "position");
      }
      else
      {
        v38 = 0;
        v37 = 0;
      }
      _R0 = *(_DWORD *)v11;
      _R1 = *(_DWORD *)(v11 + 4);
      __asm
      {
        VLDR            S2, [SP,#0x48+var_20]
        VMOV            D17, R0, R0
        VLDR            S0, [SP,#0x48+var_1C]
        VMOV            D16, R1, R1
        VMUL.F32        D17, D17, D8
        VMUL.F32        D16, D16, D8
        VADD.F32        D1, D1, D17
        VADD.F32        D0, D0, D16
        VMOV            R2, S2
        VMOV            R3, S0
      }
      objc_msgSend(v13, "setPosition:", _R2, _R3);
      v18 = *(void **)(v10 + 4 * v12);
      if ( v18 )
      {
        objc_msgSend_stret(&v35, *(const char **)(v10 + 4 * v12), "position");
        __asm { VLDR            S0, [SP,#0x48+var_28] }
      }
      else
      {
        __asm { VMOV            D0, D9 }
        v36 = 0;
        v35 = 0;
      }
      _R0 = v31;
      __asm
      {
        VLDR            S2, [R0]
        VADD.F32        D0, D0, D1
        VMOV            R1, S2
        VMOV            R0, S0
      }
      _R0 = fmodf(_R0, _R1);
      v23 = *(const char **)(v10 + 4 * v12);
      __asm { VMOV            D10, R0, R0 }
      if ( v23 )
      {
        objc_msgSend_stret(&v33, v23, "position");
        __asm { VLDR            S0, [SP,#0x48+var_2C] }
      }
      else
      {
        __asm { VMOV            D0, D9 }
        v34 = 0;
        v33 = 0;
      }
      _R0 = v32;
      __asm
      {
        VLDR            S2, [R0]
        VADD.F32        D0, D0, D1
        VMOV            R1, S2
        VMOV            R0, S0
      }
      v27 = fmodf(_R0, _R1);
      __asm { VMOV            R2, S20 }
      objc_msgSend(v18, "setPosition:", _R2, v27);
      ++v12;
      v11 += 8;
    }
    while ( v12 != 40 );
  }
  _R4 = &v39;
  __asm
  {
    VLD1.64         {D8-D9}, [R4@128]
    VLDR            D10, [R4,#0x10]
  }
}
```
// LetterManager - (void)turnOn

```
void __cdecl -[LetterManager turnOn](struct LetterManager *self, SEL a2)
{
  j__objc_msgSend((int)self, (int)"setVisible:");
}
```
// LetterManager - (void)turnOff

```
void __cdecl -[LetterManager turnOff](struct LetterManager *self, SEL a2)
{
  j__objc_msgSend((int)self, (int)"setVisible:");
}
```
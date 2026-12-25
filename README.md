# CS:APP Bomb Lab

รายงานการปลดชนวนโปรแกรม `bomb` ทั้ง 6 ด่านด้วย GDB

## สรุปคำตอบ

| Phase | Input | สิ่งที่ด่านนี้ตรวจ |
|---|---|---|
| 1 | `Border relations with Canada have never been better.` | string ต้องตรงกันทุกตัว |
| 2 | `1 2 4 8 16 32` | เริ่มที่ 1 และเพิ่มเป็น 2 เท่า |
| 3 | `1 311` | `switch` ที่จับคู่เลขสองตัว |
| 4 | `7 0` | ผลของ recursive function ต้องเป็น 0 |
| 5 | `yonuvw` | แปลงตัวอักษรผ่านตารางให้ได้ `flyers` |
| 6 | `4 3 2 1 6 5` | เรียง linked list จากมากไปน้อย |

## สภาพแวดล้อมและการเตรียมตัว

- Ubuntu 22.04.5 LTS, x86_64
- GCC 11.4.0, GDB 12.1
- `file bomb`: ELF 64-bit LSB executable, x86-64, not stripped (ยังมีชื่อฟังก์ชัน จึง `disassemble phase_1` ได้)

ก่อนรันได้ดู `disassemble explode_bomb` พบว่าแค่พิมพ์ข้อความแล้วเรียก `exit(8)` จึงตั้ง breakpoint ที่ฟังก์ชันนี้ไว้ทุกครั้ง ถ้าใส่ผิดโปรแกรมจะหยุดก่อนระเบิด

`bomb.c` ระบุว่าโปรแกรมอ่าน input จากไฟล์ได้ จึงเก็บคำตอบไว้ใน `answers.txt` บรรทัดละด่าน แล้วใช้ `run answers.txt`

ความรู้ที่ใช้ทุกด่าน: ใน x86-64 argument ตัวที่ 1, 2, 3, 4 อยู่ใน `%rdi`, `%rsi`, `%rdx`, `%rcx` และค่า return อยู่ใน `%rax` (ถ้าเป็น `int` ดูที่ `%eax`)

---

## Phase 1

### วิเคราะห์ Assembly

```
400ee4: mov  $0x402400,%esi              # argument ตัวที่ 2 = 0x402400
400ee9: call 0x401338 <strings_not_equal>
400eee: test %eax,%eax
400ef0: je   0x400ef7 <phase_1+23>       # ได้ 0 = ผ่าน
400ef2: call 0x40143a <explode_bomb>
```

ฟังก์ชันนี้เปรียบเทียบ input (`%rdi`) กับ string ที่ address `0x402400` ถ้า `strings_not_equal` ไม่คืนค่า 0 จะระเบิด

**เงื่อนไข:** input ต้องเหมือน string ที่ `0x402400` ทุกตัวอักษร

### คำสั่ง GDB และผลลัพธ์

ลองใส่ค่าผิดก่อน โดย `wrong.txt` มีคำว่า `hello`

```
(gdb) break explode_bomb
(gdb) break phase_1
(gdb) run wrong.txt
Breakpoint 2, 0x0000000000400ee0 in phase_1 ()
(gdb) x/s $rdi
0x603780 <input_strings>:	"hello"
(gdb) x/s 0x402400
0x402400:	"Border relations with Canada have never been better."
(gdb) continue
Breakpoint 1, 0x000000000040143a in explode_bomb ()
```

`$rdi` คือข้อความที่ใส่เข้าไปจริง ส่วน `0x402400` คือข้อความที่โปรแกรมต้องการ เมื่อไม่ตรงกันจึงไปที่ `explode_bomb`

รันใหม่ด้วยข้อความที่พบ แล้วดูค่า return ของ `strings_not_equal`

```
(gdb) break *0x400ee9
(gdb) run answers.txt
(gdb) nexti
0x0000000000400eee in phase_1 ()
(gdb) print $eax
$1 = 0
```

### คำตอบ

```
Border relations with Canada have never been better.
```

ผ่านเพราะ string ตรงกันทุกตัว รวมจุดท้ายประโยค `strings_not_equal` จึงคืน 0

---

## Phase 2

### วิเคราะห์ Assembly

`read_six_numbers` เรียก `sscanf` อ่านเลข 6 ตัวมาเก็บเรียงกันตั้งแต่ `%rsp`

```
400f0a: cmpl $0x1,(%rsp)         # ตัวแรกต้องเป็น 1
400f17: mov  -0x4(%rbx),%eax     # eax = เลขตัวก่อนหน้า
400f1a: add  %eax,%eax           # eax = eax * 2
400f1c: cmp  %eax,(%rbx)         # เลขตัวปัจจุบันต้องเท่ากับ eax
400f25: add  $0x4,%rbx           # ไปตัวถัดไป (int = 4 bytes)
400f29: cmp  %rbp,%rbx           # ครบแล้วหรือยัง
```

เขียนเป็น C ได้ประมาณนี้

```c
if (a[0] != 1) explode_bomb();
for (i = 1; i < 6; i++)
  if (a[i] != 2 * a[i-1]) explode_bomb();
```

**เงื่อนไข:** `a[0] = 1` และแต่ละตัวเป็น 2 เท่าของตัวก่อนหน้า

### คำสั่ง GDB และผลลัพธ์

```
(gdb) x/s 0x4025c3
0x4025c3:	"%d %d %d %d %d %d"
(gdb) break *0x400f0a
(gdb) continue
(gdb) x/6dw $rsp
0x7fffffffd680:	1	2	4	8
0x7fffffffd690:	16	32
(gdb) break *0x400f1c
(gdb) continue
(gdb) print $eax
$2 = 2
(gdb) x/dw $rbx
0x7fffffffd684:	2
```

format string ยืนยันว่าต้องใส่เลข 6 ตัว ในรอบแรกของ loop ค่าที่โปรแกรมคำนวณ (`$eax` = 1 × 2) เท่ากับเลขตัวที่สองที่ใส่ (`$rbx` ชี้ไปที่ 2)

### คำตอบ

```
1 2 4 8 16 32
```

ผ่านเพราะเริ่มที่ 1 และคูณ 2 ต่อไปทุกตัว ชุดนี้เป็นคำตอบเดียว เพราะตัวแรกถูกกำหนดไว้และตัวถัดไปขึ้นกับตัวก่อนหน้า

---

## Phase 3

### วิเคราะห์ Assembly

อ่านเลข 2 ตัว: ตัวแรก (x) อยู่ที่ `0x8(%rsp)` ตัวที่สอง (y) อยู่ที่ `0xc(%rsp)`

```
400f6a: cmpl $0x7,0x8(%rsp)
400f6f: ja   0x400fad                 # x > 7 ระเบิด
400f71: mov  0x8(%rsp),%eax
400f75: jmp  *0x402470(,%rax,8)       # กระโดดไป address ในช่องที่ x ของตาราง
...
400fbe: cmp  0xc(%rsp),%eax           # y ต้องเท่ากับ eax
```

`jmp *0x402470(,%rax,8)` คือ jump table ของ `switch (x)` แต่ละ case ใส่ค่าลง `%eax` ไม่เหมือนกัน `ja` เปรียบเทียบแบบ unsigned ค่าลบจึงกลายเป็นเลขใหญ่และไม่ผ่านด้วย

**เงื่อนไข:** x อยู่ในช่วง 0–7 และ y เท่ากับค่าของ case นั้น

### คำสั่ง GDB และผลลัพธ์

```
(gdb) x/s 0x4025cf
0x4025cf:	"%d %d"
(gdb) x/8gx 0x402470
0x402470:	0x0000000000400f7c	0x0000000000400fb9
0x402480:	0x0000000000400f83	0x0000000000400f8a
0x402490:	0x0000000000400f91	0x0000000000400f98
0x4024a0:	0x0000000000400f9f	0x0000000000400fa6
(gdb) x/2i 0x400fb9
   0x400fb9 <phase_3+118>:	mov    $0x137,%eax
   0x400fbe <phase_3+123>:	cmp    0xc(%rsp),%eax
```

เลือก x = 1 ซึ่งตรงกับช่องที่สองของตาราง คือ `0x400fb9` ที่นั่นใส่ `0x137` ลง `%eax`

0x137 = 1 × 256 + 3 × 16 + 7 = 311

```
(gdb) break *0x400fbe
(gdb) continue
(gdb) print $eax
$3 = 311
(gdb) x/2dw $rsp+8
0x7fffffffd6a8:	1	311
```

เมื่อไล่ครบทุกช่องของตารางจะได้คำตอบที่ใช้ได้ 8 คู่ ทดสอบกับโปรแกรมแล้วผ่านทุกคู่

| x | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| y | 207 | 311 | 707 | 256 | 389 | 206 | 682 | 327 |

### คำตอบ

```
1 311
```

ผ่านเพราะ x = 1 กระโดดไปที่ `0x400fb9` ได้ `%eax` = 311 เท่ากับ y

---

## Phase 4

### วิเคราะห์ Assembly

อ่านเลข 2 ตัว (x, y) แล้วเรียก `func4(x, 0, 14)`

```
40102e: cmpl $0xe,0x8(%rsp)      # x ต้องไม่เกิน 14
40103a: mov  $0xe,%edx           # argument 3 = 14
40103f: mov  $0x0,%esi           # argument 2 = 0
401044: mov  0x8(%rsp),%edi      # argument 1 = x
401048: call 0x400fce <func4>
40104d: test %eax,%eax           # func4 ต้องคืน 0
401051: cmpl $0x0,0xc(%rsp)      # y ต้องเป็น 0
```

`func4` เรียกตัวเอง แปลงเป็น C ได้ดังนี้

```c
int func4(int x, int lo, int hi) {
  int mid = lo + (hi - lo) / 2;
  if (mid > x)
    return 2 * func4(x, lo, mid - 1);
  if (mid < x)
    return 2 * func4(x, mid + 1, hi) + 1;
  return 0;                       // mid == x
}
```

เป็น binary search หาค่า x ในช่วง 0–14 โดยค่า mid แรกคือ 0 + (14 − 0) / 2 = 7

**เงื่อนไข:** `func4(x, 0, 14) = 0` และ y = 0

### คำสั่ง GDB และผลลัพธ์

ใช้ GDB เรียก `func4` ตรง ๆ กับ x ทุกค่าที่เป็นไปได้ ระหว่างที่โปรแกรมหยุดอยู่ใน `phase_4`

```
(gdb) break *0x40104d
(gdb) continue
(gdb) print $eax
$4 = 0
(gdb) x/2dw $rsp+8
0x7fffffffd6a8:	7	0
(gdb) set $i = 0
(gdb) while $i <= 14
 >printf "func4(%d,0,14) = %d\n", $i, ((int(*)(int,int,int))func4)($i,0,14)
 >set $i = $i + 1
 >end
```

| x | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ผล | **0** | **0** | 4 | **0** | 2 | 2 | 6 | **0** | 1 | 1 | 5 | 1 | 3 | 3 | 7 |

ค่า x ที่ใช้ได้คือ 0, 1, 3, 7 ตรงกับที่วิเคราะห์จากโค้ด: ถ้าต้องไปทางขวาแม้แต่ครั้งเดียว ผลจะถูกบวก 1 และไม่เป็น 0 อีก

### คำตอบ

```
7 0
```

ผ่านเพราะ mid แรกคือ 7 เท่ากับ x พอดี `func4` จึงคืน 0 ทันทีโดยไม่ต้องเรียกตัวเอง และ y = 0

---

## Phase 5

### วิเคราะห์ Assembly

```
40107f: cmp    $0x6,%eax             # ต้องยาว 6 ตัวอักษร
40108b: movzbl (%rbx,%rax,1),%ecx    # อ่านตัวอักษรทีละตัว
401096: and    $0xf,%edx             # เก็บแค่ 4 bits ล่าง
401099: movzbl 0x4024b0(%rdx),%edx   # ใช้เป็น index ของตาราง
4010a0: mov    %dl,0x10(%rsp,%rax,1) # เก็บตัวที่ได้ลง string ใหม่
4010b3: mov    $0x40245e,%esi        # string เป้าหมาย
4010bd: call   0x401338 <strings_not_equal>
```

แต่ละตัวอักษรถูก `& 0xf` ได้เลข 0–15 แล้วเอาไปหยิบตัวอักษรจากตาราง string ใหม่ที่ได้ต้องตรงกับเป้าหมาย

**เงื่อนไข:** input ยาว 6 ตัว และเมื่อแปลงผ่านตารางแล้วต้องได้ string ที่ `0x40245e`

### คำสั่ง GDB และผลลัพธ์

```
(gdb) x/s 0x40245e
0x40245e:	"flyers"
(gdb) x/16cb 0x4024b0
0x4024b0 <array.3449>:	109 'm'	97 'a'	100 'd'	117 'u'	105 'i'	101 'e'	114 'r'	115 's'
0x4024b8 <array.3449+8>:	110 'n'	102 'f'	111 'o'	116 't'	118 'v'	98 'b'	121 'y'	108 'l'
```

ทำย้อนกลับ: หาว่าแต่ละตัวของ `flyers` อยู่ index ไหน แล้วเลือกตัวอักษรที่ 4 bits ล่างเท่ากับ index นั้น

| ต้องการ | index | เลือก | ASCII | `& 0xf` |
|---|---|---|---|---|
| f | 9 | y | `0x79` | 9 |
| l | 15 | o | `0x6f` | 15 |
| y | 14 | n | `0x6e` | 14 |
| e | 5 | u | `0x75` | 5 |
| r | 6 | v | `0x76` | 6 |
| s | 7 | w | `0x77` | 7 |

```
(gdb) break *0x4010bd
(gdb) continue
(gdb) x/s $rbx
0x6038c0 <input_strings+320>:	"yonuvw"
(gdb) x/s $rdi
0x7fffffffd6a0:	"flyers"
(gdb) x/s $rsi
0x40245e:	"flyers"
```

`$rbx` คือ input เดิม ส่วน `$rdi` คือ string หลังแปลง ซึ่งตรงกับเป้าหมายใน `$rsi`

### คำตอบ

```
yonuvw
```

ผ่านเพราะแปลงแล้วได้ `flyers` ด่านนี้มีหลายคำตอบ เพราะโปรแกรมดูแค่ 4 bits ล่าง ตัวอักษรอื่นที่ 4 bits ล่างเท่ากันก็ใช้แทนได้

---

## Phase 6

### วิเคราะห์ Assembly

| ช่วง address | การทำงาน |
|---|---|
| `401106`–`401151` | อ่านเลข 6 ตัว แต่ละตัวต้องอยู่ใน 1–6 และห้ามซ้ำ |
| `401153`–`40116d` | เปลี่ยนทุกตัวเป็น `7 - a[i]` |
| `40116f`–`4011a9` | ใช้เลขที่ได้เลือก node จาก linked list ที่เริ่มที่ `0x6032d0` |
| `4011ab`–`4011d2` | ต่อ node ใหม่ตามลำดับที่เลือก |
| `4011da`–`4011f5` | ตรวจว่าแต่ละ node มีค่าไม่น้อยกว่า node ถัดไป |

จุดที่ตัดสินผลคือ

```
4011df: mov  0x8(%rbx),%rax     # rax = node ถัดไป
4011e3: mov  (%rax),%eax        # ค่าของ node ถัดไป
4011e5: cmp  %eax,(%rbx)
4011e7: jge  0x4011ee           # ปัจจุบัน >= ถัดไป = ผ่าน
```

จาก `0x8(%rbx)` ที่เป็น pointer ไป node ถัดไป ได้โครงสร้างดังนี้

```c
struct node {
  int value;          // offset 0
  int id;             // offset 4
  struct node *next;  // offset 8
};
```

**เงื่อนไข:** หลังเรียงใหม่ ค่าใน list ต้องเรียงจากมากไปน้อย

### คำสั่ง GDB และผลลัพธ์

```
(gdb) x/24wx 0x6032d0
0x6032d0 <node1>:	0x0000014c	0x00000001	0x006032e0	0x00000000
0x6032e0 <node2>:	0x000000a8	0x00000002	0x006032f0	0x00000000
0x6032f0 <node3>:	0x0000039c	0x00000003	0x00603300	0x00000000
0x603300 <node4>:	0x000002b3	0x00000004	0x00603310	0x00000000
0x603310 <node5>:	0x000001dd	0x00000005	0x00603320	0x00000000
0x603320 <node6>:	0x000001bb	0x00000006	0x00000000	0x00000000
```

แต่ละแถวคือ 1 node: ช่องแรกคือค่า ช่องที่สองคือหมายเลข ช่องที่สามคือ address ของ node ถัดไป เรียงค่าจากมากไปน้อยแล้วหาเลขที่ต้องใส่

| ลำดับ | node | ค่า | ต้องใส่ (7 − node) |
|---|---|---|---|
| 1 | 3 | `0x39c` = 924 | 4 |
| 2 | 4 | `0x2b3` = 691 | 3 |
| 3 | 5 | `0x1dd` = 477 | 2 |
| 4 | 6 | `0x1bb` = 443 | 1 |
| 5 | 1 | `0x14c` = 332 | 6 |
| 6 | 2 | `0x0a8` = 168 | 5 |

ต้องใส่ `7 - node` เพราะโปรแกรมจะเอา 7 ลบเลขที่ใส่ก่อนนำไปเลือก node ตรวจได้โดยดูค่าก่อนและหลัง loop นั้น

```
(gdb) break *0x401153
(gdb) break *0x40116f
(gdb) break *0x4011da
(gdb) continue
(gdb) x/6dw $rsp
0x7fffffffd640:	4	3	2	1
0x7fffffffd650:	6	5
(gdb) continue
(gdb) x/6dw $rsp
0x7fffffffd640:	3	4	5	6
0x7fffffffd650:	1	2
```

จากนั้นหยุดที่ `0x4011da` หลังต่อ list เสร็จ แล้วไล่ตาม pointer จาก `$rbx`

```
(gdb) continue
(gdb) set $n = $rbx
(gdb) while $n != 0
 >printf "node%d = %d\n", *(int*)($n+4), *(int*)$n
 >set $n = *(long*)($n+8)
 >end
node3 = 924
node4 = 691
node5 = 477
node6 = 443
node1 = 332
node2 = 168
```

### คำตอบ

```
4 3 2 1 6 5
```

ผ่านเพราะ list ใหม่เรียงจากมากไปน้อย และได้ทดสอบเลข 1–6 ครบทั้ง 720 แบบ (6!) พบว่าชุดนี้เป็นคำตอบเดียว

---

## ผลการทดสอบทั้งหมด

```
$ ./bomb answers.txt
Welcome to my fiendish little bomb. You have 6 phases with
which to blow yourself up. Have a nice day!
Phase 1 defused. How about the next one?
That's number 2.  Keep going!
Halfway there!
So you got that one.  Try this one.
Good work!  On to the next...
Congratulations! You've defused the bomb!
```

ผ่านครบทั้ง 6 ด่านโดยไม่ระเบิด

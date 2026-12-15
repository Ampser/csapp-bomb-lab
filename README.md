# csapp-bomb-lab
 
| Phase | คำตอบ |
|---|---|
| 1 | `Border relations with Canada have never been better.` |
| 2 | `1 2 4 8 16 32` |
| 3 | `1 311` |
| 4 | `7 0` |
| 5 | `ionefg` |
| 6 | `4 3 2 1 6 5` |

setup
```bash
cd bomb/bomb
chmod +x bomb
gdb ./bomb
```
ตั้ง `break explode_bomb` ทุกครั้งก่อน `run` เพื่อหยุดโปรแกรมก่อนระเบิด และใช้ `run answers.txt` เพื่อไม่ต้องพิมพ์คำตอบด่านที่ผ่านแล้วซ้ำ

## Phase 1: เปรียบเทียบสตริง## Phase 1: เปรียบเทียบสตริง
```
400ee4: mov    $0x402400,%esi
400ee9: call   401338 <strings_not_equal>
400eee: test   %eax,%eax
400ef0: je     400ef7
400ef2: call   40143a <explode_bomb>
```
`%rdi` คือข้อความที่พิมพ์ และ `%esi` คือแอดเดรสของสตริงคงที่ ถ้า `strings_not_equal` คืนค่า 0 (เหมือนกัน) จะกระโดดข้าม `explode_bomb`
### คำสั่ง GDB และผลลัพธ์
ทดลองป้อน `test`
```
(gdb) break phase_1
(gdb) run
(gdb) disas
(gdb) x/s $rdi
0x603780 <input_strings>:       "test"
(gdb) x/s 0x402400
0x402400:       "Border relations with Canada have never been better."
```
### คำตอบและเหตุผล
`Border relations with Canada have never been better.` เพราะตรงกับสตริงที่ `0x402400` ทุกตัวอักษร
 
### ผลการทดสอบ
`Phase 1 defused. How about the next one?`

---

## Phase 2

### การวิเคราะห์
`read_six_numbers` เก็บเลข 6 ตัวไว้บน stack ตัวละ 4 ไบต์ เริ่มที่ `(%rsp)`
```
400f0a: cmpl   $0x1,(%rsp)          # ตัวแรกต้องเป็น 1
400f17: mov    -0x4(%rbx),%eax      # ตัวก่อนหน้า
400f1a: add    %eax,%eax            # คูณ 2
400f1c: cmp    %eax,(%rbx)          # ตัวปัจจุบันต้องเท่ากัน
400f25: add    $0x4,%rbx            # ไปตัวถัดไป
400f29: cmp    %rbp,%rbx            # วนจนครบ
```
 
### คำสั่ง GDB และผลลัพธ์
```
(gdb) break phase_2
(gdb) disas
(gdb) until *0x400f0a
(gdb) x/6dw $rsp
```
ตอนทดลองป้อน `1 2 3 4 5 6` เห็นว่าเลขถูกเก็บเรียงกันบน stack เมื่อป้อนคำตอบจริงได้ผลดังนี้
```
0x7fffffff9c40:  1   2   4   8
0x7fffffff9c50:  16  32
```
 
### คำตอบและเหตุผล
`1 2 4 8 16 32` ตัวแรกเป็น 1 และแต่ละตัวถัดไปเป็น 2 เท่าของตัวก่อนหน้า
 
### ผลการทดสอบ
`That's number 2.  Keep going!`
 
---
## Phase 3

### การวิเคราะห์
- `sscanf` ใช้รูปแบบ `"%d %d"` จึงรับจำนวนเต็ม 2 ตัว
- `cmpl $0x7,0x8(%rsp)` และ `ja` บังคับให้ตัวแรกอยู่ในช่วง 0–7
- `jmp *0x402470(,%rax,8)` กระโดดไปตามแอดเดรสในตาราง โดยใช้ตัวแรกเป็นดัชนี
- แต่ละ case ใส่ค่าคงที่ลง `%eax` แล้ว `cmp 0xc(%rsp),%eax` เทียบกับตัวที่สอง
 
### คำสั่ง GDB และผลลัพธ์
```
(gdb) x/s 0x4025cf
0x4025cf:       "%d %d"
(gdb) x/8gx 0x402470
0x402470:  0x0000000000400f7c  0x0000000000400fb9
0x402480:  0x0000000000400f83  0x0000000000400f8a
0x402490:  0x0000000000400f91  0x0000000000400f98
0x4024a0:  0x0000000000400f9f  0x0000000000400fa6
(gdb) until *0x400fbe
(gdb) print $eax
$1 = 311
```
 
### คำตอบและเหตุผล
`1 311` เมื่อตัวแรกเป็น 1 โปรแกรมกระโดดไป `0x400fb9` ซึ่งทำ `mov $0x137,%eax` (0x137 = 311)
 
คำตอบอื่นที่ผ่านได้ตาม jump table: `0 207`, `2 707`, `3 256`, `4 389`, `5 206`, `6 682`, `7 327`
 
### ผลการทดสอบ
`Halfway there!`
 
---
## Phase 4
 
### การวิเคราะห์
- ต้องป้อนเลข 2 ตัว (`cmp $0x2,%eax`)
- ตัวแรกอยู่ในช่วง 0–14 (`cmpl $0xe` และ `jbe`)
- เรียก `func4(ตัวแรก, 0, 14)` ซึ่งต้องคืนค่า 0
- ตัวที่สองต้องเป็น 0 (`cmpl $0x0,0xc(%rsp)`)
 
แปลง `func4` เป็นภาษา C ได้ดังนี้
```c
int func4(int x, int lo, int hi)
{
    int mid = lo + (hi - lo) / 2;
    if (x < mid)
        return 2 * func4(x, lo, mid - 1);
    if (x > mid)
        return 2 * func4(x, mid + 1, hi) + 1;
    return 0;
}
```
 
### คำสั่ง GDB และผลลัพธ์
```
(gdb) break phase_4
(gdb) disas
(gdb) disas func4
(gdb) break *0x40104d
(gdb) continue
(gdb) print $eax
$2 = 0
```
 
### คำตอบและเหตุผล
`7 0` รอบแรก `mid = 0 + (14 - 0) / 2 = 7` ตรงกับ x จึงคืนค่า 0 ทันที
 
ตัวแรกที่เป็น 0, 1, 3 ก็ผ่านได้ (ทดสอบแล้ว) เพราะ binary search ไปทางซ้ายอย่างเดียว ผลจึงเป็น 2 × 0 = 0
 
### ผลการทดสอบ
`So you got that one.  Try this one.`
 
--- 
## Phase 5
 
### การวิเคราะห์
- ต้องป้อน 6 ตัวอักษร (`cmp $0x6,%eax` หลัง `string_length`)
- แต่ละตัวถูกเก็บเฉพาะ 4 บิตล่าง (`and $0xf,%edx`) ได้ค่า 0–15
- ใช้ค่านั้นเป็นตำแหน่งในตารางที่ `0x4024b0` (`movzbl 0x4024b0(%rdx),%edx`)
- ผลที่ได้ 6 ตัวต้องตรงกับสตริงที่ `0x40245e`
 
### คำสั่ง GDB และผลลัพธ์
```
(gdb) x/s 0x4024b0
0x4024b0 <array.3449>:  "maduiersnfotvbylSo you think you can stop the bomb with ctrl-c, do you?"
(gdb) x/s 0x40245e
0x40245e:       "flyers"
(gdb) break *0x4010b3
(gdb) continue
(gdb) x/s $rsp+0x10
0x7fffffff9c60: "flyers"
```
 
### คำตอบและเหตุผล
ใช้เฉพาะ 16 ตัวแรกของตาราง `maduiersnfotvbyl`
 
| ต้องการ | ตำแหน่งในตาราง | ตัวที่พิมพ์ | ASCII |
|---|---|---|---|
| f | 9 | i | 0x69 |
| l | 15 | o | 0x6f |
| y | 14 | n | 0x6e |
| e | 5 | e | 0x65 |
| r | 6 | f | 0x66 |
| s | 7 | g | 0x67 |
 
คำตอบคือ `ionefg`
 
### ผลการทดสอบ
`Good work!  On to the next...`
 
---
 
## Phase 6

### การวิเคราะห์
1. อ่านเลข 6 ตัว ทุกตัวต้องอยู่ในช่วง 1–6 และไม่ซ้ำกัน
2. แปลงแต่ละตัวเป็น `7 - x`
3. ใช้เลขที่แปลงแล้วเลือก node จาก linked list ที่เริ่มต้น `0x6032d0` แล้วต่อ node ใหม่ตามลำดับนั้น
4. ตรวจด้วย `cmp %eax,(%rbx)` และ `jge` ว่าค่าของ node ปัจจุบันไม่น้อยกว่าตัวถัดไป คือต้องเรียงจากมากไปน้อย
 
### คำสั่ง GDB และผลลัพธ์
```
(gdb) x/24wd 0x6032d0
0x6032d0 <node1>:  332  1  6304480  0
0x6032e0 <node2>:  168  2  6304496  0
0x6032f0 <node3>:  924  3  6304512  0
0x603300 <node4>:  691  4  6304528  0
0x603310 <node5>:  477  5  6304544  0
0x603320 <node6>:  443  6  0        0
(gdb) break *0x40116f
(gdb) continue
(gdb) x/6dw $rsp
0x7fffffff9c00:  3  4  5  6
0x7fffffff9c10:  1  2
```
 
### คำตอบและเหตุผล
เรียงค่าจากมากไปน้อย: 924, 691, 477, 443, 332, 168 ตรงกับ node `3 4 5 6 1 2`
 
ถอดการแปลงด้วย `7 - x` ได้ `4 3 2 1 6 5`
 
### ผลการทดสอบ
`Congratulations! You've defused the bomb!`
 
---
 
## ผลการทดสอบรวม
 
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

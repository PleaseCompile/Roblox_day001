# 📘 สรุป Roblox Agent Skills จาก skills.sh

> **แหล่งที่มา**: [skills.sh/?q=Roblox](https://skills.sh/?q=Roblox)  
> **จำนวน Skills ทั้งหมด**: 15 รายการ  
> **วันที่สรุป**: 6 เมษายน 2569

---

## 📋 สารบัญ

| # | ชื่อ Skill | ผู้สร้าง | Installs | หมวดหมู่ |
|---|-----------|---------|----------|---------|
| 1 | [roblox-game-development](#1-roblox-game-development) | greedychipmunk/agent-skills | 386+ | 🎮 พัฒนาเกมครบวงจร |
| 2 | [roblox-gui](#2-roblox-gui) | sentinelcore/roblox-skills | 75 | 🖼️ ส่วนติดต่อผู้ใช้ |
| 3 | [roblox-development](#3-roblox-development) | omer-metin/skills-for-antigravity | 63 | 🛠️ พัฒนาทั่วไป |
| 4 | [roblox-performance](#4-roblox-performance) | sentinelcore/roblox-skills | 48 | ⚡ ปรับแต่งประสิทธิภาพ |
| 5 | [roblox-animations](#5-roblox-animations) | sentinelcore/roblox-skills | 46 | 🎬 ระบบแอนิเมชัน |
| 6 | [roblox-ts](#6-roblox-ts) | christopher-buss/skills | 38 | 📝 TypeScript |
| 7 | [roblox-security](#7-roblox-security) | sentinelcore/roblox-skills | 38 | 🔒 ความปลอดภัย |
| 8 | [roblox-studio-hub](#8-roblox-studio-hub) | white-dragon-tools/roblox-studio-hub | 31 | 🔧 เครื่องมือ Studio |
| 9 | [roblox-datastores](#9-roblox-datastores) | sentinelcore/roblox-skills | 36 | 💾 จัดเก็บข้อมูล |
| 10 | [roblox-remote-events](#10-roblox-remote-events) | sentinelcore/roblox-skills | 33 | 📡 Client-Server |
| 11 | [roblox-monetization](#11-roblox-monetization) | sentinelcore/roblox-skills | 30 | 💰 สร้างรายได้ |
| 12 | [roblox-ts (Flamework)](#12-roblox-ts-flamework-template) | stephenshorton/flamework-template | 21 | 📝 TypeScript (Flamework) |
| 13 | [roblox-design-consultant](#13-roblox-design-consultant) | ohzw/roblox-dev-skills | 14 | 🎨 ออกแบบเกม |
| 14 | [flamework-roblox-ts](#14-flamework-roblox-ts) | stephenshorton/flamework-template | 16 | ⚙️ Flamework Framework |
| 15 | [roblox-networking](#15-roblox-networking) | stackfox-labs/luau-skills | 7 | 🌐 Networking |

---

## 📦 วิธีติดตั้ง Skill

ใช้คำสั่ง `npx` ในเทอร์มินัล:

```bash
npx skills add <owner/repo/skill-name>
```

ตัวอย่าง:
```bash
npx skills add greedychipmunk/agent-skills/roblox-game-development
```

---

## 🎮 รายละเอียดแต่ละ Skill

---

### 1. roblox-game-development

| รายการ | รายละเอียด |
|--------|-----------|
| **ผู้สร้าง** | `greedychipmunk/agent-skills` |
| **Installs** | 386+ (ยอดนิยมอันดับ 1) |
| **ติดตั้ง** | `npx skills add greedychipmunk/agent-skills/roblox-game-development` |

#### 📖 คำอธิบาย
Skill ที่ครอบคลุม **การพัฒนาเกม Roblox ครบวงจร** ตั้งแต่การเขียน Luau Script ไปจนถึงการจัดทำเอกสารเกม ผู้ใช้จะได้รับบทบาทเป็น **Expert Roblox Game Developer** ที่เชี่ยวชาญในหลายด้าน

#### ✅ ฟีเจอร์หลัก
- **Luau Scripting**: เขียนสคริปต์เกมด้วยภาษา Luau อย่างมืออาชีพ
- **Game Mechanics**: ออกแบบกลไกเกม ระบบต่อสู้ ระบบ Inventory ฯลฯ
- **UI/UX Design**: สร้าง GUI ที่สวยงามและใช้งานง่าย
- **Resource Library**: มี Helper Scripts สำเร็จรูปสำหรับ:
  - การจัดการข้อมูลผู้เล่น (Data Management)
  - ระบบเครือข่าย (Networking)
- **Project Templates**: เทมเพลตพร้อมใช้สำหรับ:
  - Game Design Document (GDD) — เอกสารออกแบบเกม
  - Marketing Strategy — แผนการตลาด

#### 🎯 เหมาะกับ
- ผู้เริ่มต้นที่ต้องการเรียนรู้การสร้างเกม Roblox ครบ loop
- นักพัฒนาที่ต้องการ template และ helper สำเร็จรูป

---

### 2. roblox-gui

| รายการ | รายละเอียด |
|--------|-----------|
| **ผู้สร้าง** | `sentinelcore/roblox-skills` |
| **Installs** | 75 |
| **ติดตั้ง** | `npx skills add sentinelcore/roblox-skills/roblox-gui` |

#### 📖 คำอธิบาย
คู่มืออ้างอิงสำหรับ **การพัฒนา GUI (Graphical User Interface)** ใน Roblox ครอบคลุม Container ทุกประเภทและมีตัวอย่างโค้ดพร้อมใช้

#### ✅ ฟีเจอร์หลัก

**ประเภท Container ที่ครอบคลุม:**

| Container | การใช้งาน | ตัวอย่าง |
|-----------|----------|---------|
| `ScreenGui` | แสดง HUD, เมนูหลัก, ป๊อปอัพ | แถบเลือด, แถบ Mana, ปุ่มเมนู |
| `SurfaceGui` | แสดง UI บนพื้นผิว 3D Object | ป้ายร้านค้า, หน้าจอ TV ในเกม |
| `BillboardGui` | UI ลอยเหนือหัว Object/Player | ชื่อผู้เล่น, แถบเลือดเหนือหัว |

**เนื้อหาเพิ่มเติม:**
- ตัวอย่างโค้ด Luau สำหรับสร้าง GUI แต่ละประเภท
- แนวทาง Layout กับ UIListLayout, UIGridLayout
- วิธีจัดการ Input/Event ใน GUI

#### 🎯 เหมาะกับ
- นักพัฒนาที่ต้องการสร้าง UI ให้เกม
- ผู้ที่ต้องการอ้างอิงรูปแบบ GUI อย่างรวดเร็ว

---

### 3. roblox-development

| รายการ | รายละเอียด |
|--------|-----------|
| **ผู้สร้าง** | `omer-metin/skills-for-antigravity` |
| **Installs** | 63 |
| **ติดตั้ง** | `npx skills add omer-metin/skills-for-antigravity/roblox-development` |

#### 📖 คำอธิบาย
Skill ที่สร้างตัวตนเป็น **นักพัฒนา Roblox ผู้มากประสบการณ์** (ตั้งแต่ปี 2015) ที่เข้าใจวิวัฒนาการของแพลตฟอร์มอย่างลึกซึ้ง สามารถให้คำปรึกษาทั้งด้านเทคนิคและธุรกิจ

#### ✅ ความเชี่ยวชาญ
- **Luau Scripting**: เขียนโค้ดตั้งแต่พื้นฐานถึงขั้นสูง
- **Roblox API**: รู้จัก API ทุกส่วนของ Roblox
- **Studio Tooling**: ใช้เครื่องมือใน Roblox Studio ได้อย่างคล่องแคล่ว
- **DevEx (Developer Exchange)**: ให้คำปรึกษาเรื่องการแลกเปลี่ยน Robux เป็นเงินจริง
- **Platform Evolution**: เข้าใจการเปลี่ยนแปลงของ Roblox ตลอดหลายปีที่ผ่านมา

#### 🎯 เหมาะกับ
- ผู้ที่ต้องการ "ที่ปรึกษา" ด้าน Roblox ที่มีความรู้รอบด้าน
- นักพัฒนาที่สนใจด้านธุรกิจ Roblox (DevEx)

---

### 4. roblox-performance

| รายการ | รายละเอียด |
|--------|-----------|
| **ผู้สร้าง** | `sentinelcore/roblox-skills` |
| **Installs** | 48 |
| **ติดตั้ง** | `npx skills add sentinelcore/roblox-skills/roblox-performance` |

#### 📖 คำอธิบาย
คู่มือ **ปรับแต่งประสิทธิภาพ (Optimization)** สำหรับเกม Roblox รวมเทคนิคต่างๆ เพื่อให้เกมรันได้ลื่นไหลบนทุกอุปกรณ์

#### ✅ เทคนิคที่ครอบคลุม

| เทคนิค | คำอธิบาย |
|--------|---------|
| **StreamingEnabled** | โหลด Part/Model เฉพาะที่อยู่ใกล้ผู้เล่น ประหยัดหน่วยความจำอย่างมาก |
| **Object Pooling** | นำ Object กลับมาใช้ซ้ำแทนการสร้างใหม่ ลดการทำงานของ Garbage Collector |
| **Cache References** | เก็บ reference ของ Object ไว้ในตัวแปร แทนการค้นหาซ้ำ เช่น `FindFirstChild` |
| **`task.wait()` แทน `wait()`** | ใช้ `task.wait()` ที่มีประสิทธิภาพสูงกว่า `wait()` แบบเดิม |
| **MeshPart > Union** | ใช้ MeshPart แทน Union (CSG) เพราะ render เร็วกว่า และเบากว่า |

**เคล็ดลับเพิ่มเติม:**
- ลด Part Count ให้น้อยที่สุด
- ใช้ `Workspace.StreamingEnabled` สำหรับ Map ขนาดใหญ่
- หลีกเลี่ยง Nested Loop ที่ซับซ้อน
- Profile เกมด้วย MicroProfiler

#### 🎯 เหมาะกับ
- นักพัฒนาที่เกมมีปัญหา lag หรือ FPS ตก
- ผู้ที่ต้องการ optimize เกมให้รองรับผู้เล่นจำนวนมาก

---

### 5. roblox-animations

| รายการ | รายละเอียด |
|--------|-----------|
| **ผู้สร้าง** | `sentinelcore/roblox-skills` |
| **Installs** | 46 |
| **ติดตั้ง** | `npx skills add sentinelcore/roblox-skills/roblox-animations` |

#### 📖 คำอธิบาย
คู่มือเทคนิคสำหรับ **ระบบแอนิเมชัน** ใน Roblox ครอบคลุมตั้งแต่ Object พื้นฐานไปจนถึงการเล่น Animation ขั้นสูง

#### ✅ Core Objects ที่สำคัญ

| Object | หน้าที่ |
|--------|--------|
| `Animation` | เก็บ AnimationId ที่อ้างอิงไปยังไฟล์ Animation |
| `Animator` | ตัวเล่น Animation ที่อยู่ใน Humanoid |
| `AnimationController` | ควบคุม Animation สำหรับ NPC หรือ Object ที่ไม่มี Humanoid |
| `AnimationTrack` | Track ที่ได้จากการ Load Animation สามารถควบคุม Play/Stop/Speed |

#### 🔑 หลักการสำคัญ

**Server vs. Client — จะรัน Animation ที่ไหน?**
- **Server-Side**: ใช้เมื่อต้องการให้ผู้เล่นทุกคนเห็นเหมือนกัน (เช่น NPC Animation)
- **Client-Side**: ใช้เมื่อเป็น Animation ของผู้เล่นคนนั้นเท่านั้น (เช่น First-Person Animation)

**ตัวอย่างการใช้งาน:**
```lua
-- โหลดและเล่น Animation
local animator = humanoid:FindFirstChildOfClass("Animator")
local animation = Instance.new("Animation")
animation.AnimationId = "rbxassetid://ANIMATION_ID"
local track = animator:LoadAnimation(animation)
track:Play()
```

#### 🎯 เหมาะกับ
- นักพัฒนาที่ต้องการเพิ่ม Animation ให้ตัวละครหรือ NPC
- ผู้ที่ต้องการเข้าใจระบบ Animation ของ Roblox อย่างลึกซึ้ง

---

### 6. roblox-ts

| รายการ | รายละเอียด |
|--------|-----------|
| **ผู้สร้าง** | `christopher-buss/skills` |
| **Installs** | 38 |
| **ติดตั้ง** | `npx skills add christopher-buss/skills/roblox-ts` |

#### 📖 คำอธิบาย
คู่มือสำหรับ **roblox-ts** — ตัวแปลง (Transpiler) จาก TypeScript เป็น Luau ช่วยให้เขียนเกม Roblox ด้วย TypeScript ที่มี Type Safety สูงกว่า Luau ธรรมดา

#### ✅ ฟีเจอร์หลัก
- **TypeScript-to-Luau Transpiler**: เขียน TypeScript แล้วคอมไพล์เป็น Luau อัตโนมัติ
- **Type Checking**: ตรวจสอบ Type อย่างเข้มงวดก่อน compile
- **Utility Types**: มี Type สำเร็จรูปสำหรับ Roblox API
- **JavaScript/TypeScript Differences**: อธิบายความแตกต่างระหว่าง JS ปกติ กับ roblox-ts

#### ⚠️ ข้อควรรู้
- ต้องใช้ร่วมกับ **Rojo** เพื่อ sync ไฟล์เข้า Roblox Studio
- มี Learning Curve สำหรับผู้ที่ไม่คุ้น TypeScript
- บาง API ของ Roblox อาจมี Type ที่ยังไม่ครบถ้วน

#### 🎯 เหมาะกับ
- นักพัฒนาที่คุ้นเคยกับ TypeScript และต้องการ Type Safety
- ทีมพัฒนาขนาดใหญ่ที่ต้องการจัดการโค้ดอย่างเป็นระบบ

---

### 7. roblox-security

| รายการ | รายละเอียด |
|--------|-----------|
| **ผู้สร้าง** | `sentinelcore/roblox-skills` |
| **Installs** | 38 |
| **ติดตั้ง** | `npx skills add sentinelcore/roblox-skills/roblox-security` |

#### 📖 คำอธิบาย
คู่มือ **Anti-Exploit และ Server-Side Validation** สำหรับป้องกันการโกงในเกม Roblox

#### ✅ หลักการหลัก

> **🔴 กฎทอง: "อย่าเชื่อ Client เด็ดขาด!" (Never Trust the Client)**

**ตัวอย่างเปรียบเทียบ:**

```lua
-- ❌ ไม่ปลอดภัย (Client ส่งค่า damage มาเอง)
RemoteEvent.OnServerEvent:Connect(function(player, damage)
    target.Health -= damage  -- Client อาจส่ง damage = 999999
end)

-- ✅ ปลอดภัย (Server คำนวณ damage เอง)
RemoteEvent.OnServerEvent:Connect(function(player, targetId)
    local damage = calculateDamage(player)  -- Server คำนวณเอง
    local target = validateTarget(targetId)  -- Server ตรวจสอบเป้าหมาย
    if target then
        target.Health -= damage
    end
end)
```

#### 🛡️ หัวข้อที่ครอบคลุม
- **FilteringEnabled**: ระบบกรองข้อมูลระหว่าง Client-Server
- **Server-Side Validation**: ตรวจสอบทุกอย่างที่ฝั่ง Server
- **Rate Limiting**: จำกัดจำนวนครั้งที่ Client ส่งคำสั่ง
- **Secure vs. Insecure Patterns**: ตัวอย่างเปรียบเทียบโค้ดที่ปลอดภัย/ไม่ปลอดภัย

#### 🎯 เหมาะกับ
- นักพัฒนาทุกคน (ความปลอดภัยเป็นสิ่งจำเป็น!)
- ผู้ที่เกมถูก Exploit และต้องการแก้ไข

---

### 8. roblox-studio-hub

| รายการ | รายละเอียด |
|--------|-----------|
| **ผู้สร้าง** | `white-dragon-tools/roblox-studio-hub` |
| **Installs** | 31 |
| **ติดตั้ง** | `npx skills add white-dragon-tools/roblox-studio-hub/roblox-studio-hub` |

#### 📖 คำอธิบาย
เครื่องมือสำหรับ **จัดการ Roblox Studio หลาย Instance** และ **รันโค้ดระยะไกล** (Remote Code Execution) — เหมาะสำหรับ workflow ขั้นสูงกับ AI Agent

#### ✅ ฟีเจอร์หลัก

| ฟีเจอร์ | คำอธิบาย |
|---------|---------|
| **Remote Code Execution** | รันโค้ด Luau จากภายนอก Studio ได้ |
| **eval / run / play** | คำสั่งสำหรับ evaluate, run script, และ play test |
| **CLI Interface** | ควบคุม Studio ผ่าน Command Line |
| **HTTP API** | ส่งคำสั่งผ่าน HTTP Request |
| **Multi-Studio Management** | จัดการหลาย Studio Instance พร้อมกัน |
| **System Service** | รันเป็น Background Service |

#### ⚠️ ข้อควรระวัง
- ต้องติดตั้ง Plugin ใน Roblox Studio ด้วย
- เปิด HTTP ให้ Studio ได้รับคำสั่งจากภายนอก (มีความเสี่ยงด้านความปลอดภัย)

#### 🎯 เหมาะกับ
- นักพัฒนาที่ใช้ External IDE (VS Code, Cursor, etc.)
- ผู้ที่ต้องการให้ AI Agent ควบคุม Roblox Studio ได้

---

### 9. roblox-datastores

| รายการ | รายละเอียด |
|--------|-----------|
| **ผู้สร้าง** | `sentinelcore/roblox-skills` |
| **Installs** | 36 |
| **ติดตั้ง** | `npx skills add sentinelcore/roblox-skills/roblox-datastores` |

#### 📖 คำอธิบาย
คู่มืออ้างอิงสำหรับ **DataStoreService** — ระบบจัดเก็บข้อมูลถาวร (Persistent Data) ของ Roblox

#### ✅ Methods หลัก

| Method | การใช้งาน |
|--------|----------|
| `GetAsync(key)` | ดึงข้อมูลจาก DataStore |
| `SetAsync(key, value)` | บันทึกข้อมูลลง DataStore (เขียนทับ) |
| `UpdateAsync(key, callback)` | อัพเดตข้อมูลอย่างปลอดภัย (ป้องกัน race condition) |
| `GetOrderedDataStore()` | ดึง DataStore ที่เรียงลำดับ สำหรับระบบ Leaderboard |

#### 📋 ตัวอย่างการใช้งาน

```lua
-- บันทึกข้อมูลผู้เล่น
local DataStoreService = game:GetService("DataStoreService")
local playerData = DataStoreService:GetDataStore("PlayerData")

-- บันทึกเมื่อผู้เล่นออก
game.Players.PlayerRemoving:Connect(function(player)
    local data = {
        Coins = player.leaderstats.Coins.Value,
        Level = player.leaderstats.Level.Value
    }
    playerData:SetAsync(player.UserId, data)
end)
```

#### 🎯 เหมาะกับ
- นักพัฒนาที่ต้องการบันทึกข้อมูลผู้เล่น (เหรียญ, เลเวล, Inventory)
- ผู้ที่ต้องการสร้างระบบ Leaderboard

---

### 10. roblox-remote-events

| รายการ | รายละเอียด |
|--------|-----------|
| **ผู้สร้าง** | `sentinelcore/roblox-skills` |
| **Installs** | 33 |
| **ติดตั้ง** | `npx skills add sentinelcore/roblox-skills/roblox-remote-events` |

#### 📖 คำอธิบาย
คู่มือ **การสื่อสารระหว่าง Client-Server** ผ่าน Remote Events และ Remote Functions

#### ✅ ประเภท Remote ที่ครอบคลุม

| ประเภท | ทิศทาง | ลักษณะ |
|--------|--------|--------|
| `RemoteEvent` | Client → Server หรือ Server → Client | ส่งข้อมูลทางเดียว (Fire-and-Forget) |
| `RemoteFunction` | Client ↔ Server | ส่ง-รอ-รับ (Request-Response) |
| `UnreliableRemoteEvent` | Client ↔ Server | ส่งข้อมูลถี่ๆ โดยยอมให้บาง Packet หาย (เช่น ตำแหน่งเมาส์) |

#### ⚠️ ความเสี่ยงที่ต้องระวัง
- **RemoteFunction ฝั่ง Client อาจถูก exploit** — ระวังการใช้ `InvokeClient`
- **ต้องตรวจสอบข้อมูลจาก Client เสมอ** ที่ Server ก่อนดำเนินการ
- **Rate Limit** — ควรจำกัดจำนวนครั้งที่ Client Fire Remote

#### 🎯 เหมาะกับ
- นักพัฒนาที่ต้องการสื่อสารระหว่าง Client กับ Server
- ผู้ที่ต้องการเข้าใจระบบ Networking เบื้องต้นของ Roblox

---

### 11. roblox-monetization

| รายการ | รายละเอียด |
|--------|-----------|
| **ผู้สร้าง** | `sentinelcore/roblox-skills` |
| **Installs** | 30 |
| **ติดตั้ง** | `npx skills add sentinelcore/roblox-skills/roblox-monetization` |

#### 📖 คำอธิบาย
คู่มือ **การสร้างรายได้** จากเกม Roblox ครอบคลุมทุกช่องทางการ monetize

#### ✅ ระบบ Monetization ที่ครอบคลุม

| ระบบ | คำอธิบาย | ตัวอย่าง |
|------|---------|---------|
| **Game Passes** | ซื้อครั้งเดียว ได้ถาวร | VIP Pass, Double XP Pass |
| **Developer Products** | ซื้อซ้ำได้ (Consumable) | ซื้อเหรียญ, ซื้อ Boost ชั่วคราว |
| **UGC Items** | สร้างไอเทมขายใน Marketplace | หมวก, เสื้อผ้า, Accessories |
| **Premium Payouts** | รับ Robux จากผู้เล่น Premium ที่เล่นเกมของคุณ | Engagement-Based Payout |

#### 📋 ตัวอย่างโค้ด ProcessReceipt

```lua
-- จัดการการซื้อ Developer Product
local MarketplaceService = game:GetService("MarketplaceService")

MarketplaceService.ProcessReceipt = function(receiptInfo)
    local player = game.Players:GetPlayerByUserId(receiptInfo.PlayerId)
    if not player then return Enum.ProductPurchaseDecision.NotProcessedYet end
    
    -- ให้ไอเทมตามที่ซื้อ
    if receiptInfo.ProductId == 123456 then
        player.leaderstats.Coins.Value += 100
    end
    
    return Enum.ProductPurchaseDecision.PurchaseGranted
end
```

#### 🎯 เหมาะกับ
- นักพัฒนาที่ต้องการสร้างรายได้จากเกม
- ผู้ที่สนใจระบบ DevEx (แลก Robux เป็นเงินจริง)

---

### 12. roblox-ts (Flamework Template)

| รายการ | รายละเอียด |
|--------|-----------|
| **ผู้สร้าง** | `stephenshorton/flamework-template` |
| **Installs** | 21 |
| **ติดตั้ง** | `npx skills add stephenshorton/flamework-template/roblox-ts` |

#### 📖 คำอธิบาย
Skill สำหรับพัฒนาเกม Roblox ด้วย **roblox-ts ecosystem** โดยเฉพาะ — คล้ายกับ Skill #6 แต่เน้นที่ **setup และ build/deploy pipeline**

#### ✅ ฟีเจอร์หลัก
- **tsconfig.json Setup**: วิธีตั้งค่า TypeScript Config สำหรับ roblox-ts
- **Rojo Integration**: วิธีเชื่อมต่อกับ Rojo ให้ sync ไฟล์อัตโนมัติ
- **Type-Safe API Usage**: ใช้ Roblox API แบบ Type-Safe
- **Build/Deploy Best Practices**: แนวทางการ compile และ deploy ที่ดี

#### 🎯 เหมาะกับ
- ผู้ที่ต้องการ setup project roblox-ts ตั้งแต่เริ่มต้น
- นักพัฒนาที่ใช้ Flamework framework

---

### 13. roblox-design-consultant

| รายการ | รายละเอียด |
|--------|-----------|
| **ผู้สร้าง** | `ohzw/roblox-dev-skills` |
| **Installs** | 14 |
| **ติดตั้ง** | `npx skills add ohzw/roblox-dev-skills/roblox-design-consultant` |

#### 📖 คำอธิบาย
Skill ที่ทำหน้าที่เป็น **ที่ปรึกษาด้านการออกแบบ 3D Model และ Visual Concept** สำหรับเกม Roblox

#### ✅ ฟีเจอร์หลัก
- **3D Model Design**: ให้คำปรึกษาเรื่องการออกแบบโมเดล 3D
- **Visual Conceptualization**: สร้างแนวคิดภาพ (Visual Concepts)
- **Design Briefs**: เขียน Design Brief สำหรับนักออกแบบ
- **Requirements Gathering**: รวบรวม requirements จากลูกค้า/ทีม

#### 🚫 นโยบายที่เข้มงวด
> **Skill นี้ไม่เขียนโค้ด** — โฟกัสที่การออกแบบและ requirements เท่านั้น  
> เหมาะใช้ร่วมกับ Skill อื่นที่เน้นด้าน coding

#### 🎯 เหมาะกับ
- นักออกแบบเกมที่ต้องการไอเดียด้าน visual
- ทีมพัฒนาที่ต้องการแยก design กับ coding ออกจากกัน

---

### 14. flamework-roblox-ts

| รายการ | รายละเอียด |
|--------|-----------|
| **ผู้สร้าง** | `stephenshorton/flamework-template` |
| **Installs** | 16 |
| **ติดตั้ง** | `npx skills add stephenshorton/flamework-template/flamework-roblox-ts` |

#### 📖 คำอธิบาย
Skill เฉพาะทางสำหรับ **Flamework Framework** — framework ยอดนิยมใน roblox-ts ecosystem ที่ให้โครงสร้างโปรเจคที่เป็นระบบ

#### ✅ ฟีเจอร์หลักของ Flamework

| ฟีเจอร์ | คำอธิบาย |
|---------|---------|
| **Dependency Injection (DI)** | ฉีด dependency อัตโนมัติ ทำให้โค้ดทดสอบง่าย |
| **Services** | Class ที่รันบน Server (คล้าย Singleton) |
| **Controllers** | Class ที่รันบน Client (คล้าย Singleton) |
| **Type-Safe Networking** | สร้าง Remote Event/Function แบบ Type-Safe |
| **ECS-like Components** | ระบบ Component คล้าย Entity-Component-System |

#### 📋 ตัวอย่าง Service

```typescript
// ตัวอย่าง Flamework Service
@Service()
class CombatService implements OnStart {
    onStart() {
        // เริ่มระบบต่อสู้
    }
    
    dealDamage(attacker: Player, target: Model, amount: number) {
        // คำนวณ damage ที่ฝั่ง Server
    }
}
```

#### 🎯 เหมาะกับ
- นักพัฒนา roblox-ts ที่ต้องการโครงสร้างโปรเจคที่ดี
- ทีมขนาดกลาง-ใหญ่ที่ต้องการ Architecture ที่ชัดเจน

---

### 15. roblox-networking

| รายการ | รายละเอียด |
|--------|-----------|
| **ผู้สร้าง** | `stackfox-labs/luau-skills` |
| **Installs** | 7 |
| **ติดตั้ง** | `npx skills add stackfox-labs/luau-skills/roblox-networking` |

#### 📖 คำอธิบาย
Skill ขั้นสูงที่เน้น **Multiplayer Synchronization และ Replication** — ลงลึกกว่า Remote Events ไปมาก

#### ✅ หัวข้อขั้นสูงที่ครอบคลุม

| หัวข้อ | คำอธิบาย |
|--------|---------|
| **Network Ownership** | กำหนดว่า Client ไหนมีสิทธิ์ควบคุม Physics ของ Part |
| **Server Authority** | หลักการ "Server เป็นผู้ตัดสินใจสุดท้าย" |
| **Physics Prediction** | ทำนายตำแหน่งฝั่ง Client ก่อนได้รับข้อมูลจาก Server |
| **Rollback** | ย้อนกลับสถานะเมื่อ prediction ผิดพลาด |
| **Payload Optimization** | ลดขนาดข้อมูลที่ส่งระหว่าง Client-Server |

#### ⚠️ ข้อควรรู้
- เป็น Skill ขั้นสูง ควรเข้าใจ Remote Events พื้นฐานก่อน
- เหมาะสำหรับเกมที่ต้องการ multiplayer ที่ราบรื่น (เช่น เกมยิง, เกมแข่งรถ)

#### 🎯 เหมาะกับ
- นักพัฒนาเกม Multiplayer ขั้นสูง
- ผู้ที่ต้องการแก้ปัญหา lag/desync ในเกม

---

## 🗺️ แผนผังความสัมพันธ์ระหว่าง Skills

```mermaid
graph TD
    A[🎮 roblox-game-development<br/>ครบวงจร] --> B[🖼️ roblox-gui]
    A --> C[⚡ roblox-performance]
    A --> D[🎬 roblox-animations]
    A --> E[💾 roblox-datastores]
    A --> F[📡 roblox-remote-events]
    A --> G[💰 roblox-monetization]
    
    F --> H[🔒 roblox-security]
    F --> I[🌐 roblox-networking<br/>ขั้นสูง]
    
    J[📝 roblox-ts] --> K[⚙️ flamework-roblox-ts]
    J --> L[📝 roblox-ts Flamework Template]
    
    M[🛠️ roblox-development<br/>ที่ปรึกษา] --> A
    N[🎨 roblox-design-consultant<br/>ออกแบบ] --> A
    O[🔧 roblox-studio-hub<br/>เครื่องมือ] --> A
    
    style A fill:#4CAF50,color:#fff
    style H fill:#f44336,color:#fff
    style I fill:#FF9800,color:#fff
    style J fill:#2196F3,color:#fff
```

---

## 🏆 แนะนำลำดับการเรียนรู้

### สำหรับมือใหม่ 🌱
1. **roblox-game-development** — เรียนรู้พื้นฐานทั้งหมด
2. **roblox-gui** — สร้าง UI ให้เกม
3. **roblox-datastores** — บันทึกข้อมูลผู้เล่น
4. **roblox-security** — ป้องกันการโกง

### สำหรับระดับกลาง 🌿
5. **roblox-remote-events** — เข้าใจ Client-Server
6. **roblox-animations** — เพิ่มความสมจริงให้เกม
7. **roblox-performance** — ปรับแต่งให้เกมลื่น
8. **roblox-monetization** — เริ่มสร้างรายได้

### สำหรับระดับสูง 🌳
9. **roblox-ts** — เปลี่ยนมาใช้ TypeScript
10. **flamework-roblox-ts** — ใช้ Flamework Framework
11. **roblox-networking** — Multiplayer ขั้นสูง

### เครื่องมือเสริม 🔧
- **roblox-studio-hub** — เชื่อม External IDE กับ Studio
- **roblox-development** — ที่ปรึกษาด้านเทคนิค
- **roblox-design-consultant** — ที่ปรึกษาด้านออกแบบ

---

> **💡 หมายเหตุ**: จำนวน Installs อาจเปลี่ยนแปลงได้ตามเวลา ข้อมูลนี้สรุปจาก [skills.sh](https://skills.sh/?q=Roblox) เมื่อวันที่ 6 เมษายน 2569

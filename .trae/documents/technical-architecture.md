## 1. 架构设计

```mermaid
graph TB
    subgraph "前端层"
        "React + Vite + Tailwind"
        "Zustand 状态管理"
        "WebRTC 视频通话"
    end
    subgraph "后端层"
        "Express + TypeScript"
        "WebSocket 信令服务"
        "RESTful API"
    end
    subgraph "数据层"
        "SQLite 数据库"
        "本地文件存储"
    end
    "React + Vite + Tailwind" --> "RESTful API"
    "React + Vite + Tailwind" --> "WebSocket 信令服务"
    "WebRTC 视频通话" --> "WebSocket 信令服务"
    "RESTful API" --> "SQLite 数据库"
    "RESTful API" --> "本地文件存储"
    "WebSocket 信令服务" --> "SQLite 数据库"
```

## 2. 技术说明

- **前端**：React@18 + TailwindCSS@3 + Vite
- **初始化工具**：vite-init（react-express-ts 模板）
- **后端**：Express@4 + TypeScript（ESM 模式）
- **数据库**：SQLite（better-sqlite3），开发阶段使用 Mock 数据
- **视频通话**：WebRTC（使用 simple-peer 库），WebSocket 信令
- **状态管理**：Zustand

## 3. 路由定义

| 路由 | 用途 |
|------|------|
| `/` | 预约大厅首页，展示顾问列表与预约表单 |
| `/room/:roomId` | 视频咨询室，核心交互页面 |
| `/records` | 咨询记录页，历史咨询与聊天记录 |

## 4. API 定义

### 4.1 预约相关

```typescript
interface Appointment {
  id: string;
  patientId: string;
  consultantId: string;
  date: string;
  timeSlot: string;
  description: string;
  status: "pending" | "confirmed" | "in_progress" | "completed" | "cancelled";
  createdAt: string;
}

// POST /api/appointments - 创建预约
// GET /api/appointments?patientId= - 查询患者预约
// PATCH /api/appointments/:id/status - 更新预约状态
```

### 4.2 顾问相关

```typescript
interface Consultant {
  id: string;
  name: string;
  avatar: string;
  specialty: string;
  rating: number;
  availableSlots: string[];
}

// GET /api/consultants - 获取顾问列表
// GET /api/consultants/:id - 获取顾问详情
```

### 4.3 聊天记录相关

```typescript
interface ChatMessage {
  id: string;
  roomId: string;
  senderId: string;
  senderRole: "patient" | "consultant";
  content: string;
  type: "text" | "image" | "system";
  timestamp: string;
}

// GET /api/rooms/:roomId/messages - 获取聊天记录（支持中断恢复）
// POST /api/rooms/:roomId/messages - 发送消息
```

### 4.4 就诊资料相关

```typescript
interface MedicalRecord {
  id: string;
  patientId: string;
  roomId: string;
  fileName: string;
  fileUrl: string;
  fileType: string;
  uploadedAt: string;
  privacyConfirmed: boolean;
}

// POST /api/rooms/:roomId/records - 上传病历（需隐私确认）
// GET /api/rooms/:roomId/records - 获取就诊资料列表
```

### 4.5 问题与待办相关

```typescript
interface Question {
  id: string;
  roomId: string;
  consultantId: string;
  content: string;
  timestamp: string;
}

interface TodoItem {
  id: string;
  roomId: string;
  consultantId: string;
  content: string;
  completed: boolean;
  createdAt: string;
  completedAt?: string;
}

// POST /api/rooms/:roomId/questions - 记录问题
// GET /api/rooms/:roomId/questions - 获取问题列表
// POST /api/rooms/:roomId/todos - 创建待办
// PATCH /api/rooms/:roomId/todos/:id - 更新待办状态
// GET /api/rooms/:roomId/todos - 获取待办列表
```

### 4.6 隐私确认相关

```typescript
interface PrivacyConsent {
  id: string;
  patientId: string;
  roomId: string;
  confirmedAt: string;
  policyVersion: string;
}

// POST /api/privacy/consent - 提交隐私确认
// GET /api/privacy/policy - 获取隐私政策文本
```

## 5. 服务器架构图

```mermaid
graph LR
    "Controller 层" --> "Service 层"
    "Service 层" --> "Repository 层"
    "Repository 层" --> "SQLite 数据库"
    "WebSocket 信令" --> "Service 层"
```

## 6. 数据模型

### 6.1 数据模型定义

```mermaid
erDiagram
    "Patient" ||--o{ "Appointment" : "创建"
    "Consultant" ||--o{ "Appointment" : "接收"
    "Appointment" ||--|| "Room" : "关联"
    "Room" ||--o{ "ChatMessage" : "包含"
    "Room" ||--o{ "MedicalRecord" : "包含"
    "Room" ||--o{ "Question" : "包含"
    "Room" ||--o{ "TodoItem" : "包含"
    "Patient" ||--o{ "PrivacyConsent" : "签署"
    "Patient" {
        string id PK
        string name
        string phone
        string avatar
    }
    "Consultant" {
        string id PK
        string name
        string specialty
        number rating
        string avatar
    }
    "Appointment" {
        string id PK
        string patientId FK
        string consultantId FK
        string date
        string timeSlot
        string description
        string status
    }
    "Room" {
        string id PK
        string appointmentId FK
        string status
    }
    "ChatMessage" {
        string id PK
        string roomId FK
        string senderId
        string senderRole
        string content
        string type
        string timestamp
    }
    "MedicalRecord" {
        string id PK
        string roomId FK
        string patientId FK
        string fileName
        string fileUrl
        boolean privacyConfirmed
    }
    "Question" {
        string id PK
        string roomId FK
        string content
        string timestamp
    }
    "TodoItem" {
        string id PK
        string roomId FK
        string content
        boolean completed
    }
    "PrivacyConsent" {
        string id PK
        string patientId FK
        string roomId FK
        string confirmedAt
    }
```

### 6.2 数据定义语言

```sql
CREATE TABLE patients (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  phone TEXT NOT NULL UNIQUE,
  avatar TEXT DEFAULT ''
);

CREATE TABLE consultants (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  specialty TEXT NOT NULL,
  rating REAL DEFAULT 5.0,
  avatar TEXT DEFAULT ''
);

CREATE TABLE appointments (
  id TEXT PRIMARY KEY,
  patient_id TEXT NOT NULL REFERENCES patients(id),
  consultant_id TEXT NOT NULL REFERENCES consultants(id),
  date TEXT NOT NULL,
  time_slot TEXT NOT NULL,
  description TEXT DEFAULT '',
  status TEXT DEFAULT 'pending' CHECK(status IN ('pending','confirmed','in_progress','completed','cancelled')),
  created_at TEXT DEFAULT (datetime('now'))
);

CREATE TABLE rooms (
  id TEXT PRIMARY KEY,
  appointment_id TEXT NOT NULL REFERENCES appointments(id),
  status TEXT DEFAULT 'active'
);

CREATE TABLE chat_messages (
  id TEXT PRIMARY KEY,
  room_id TEXT NOT NULL REFERENCES rooms(id),
  sender_id TEXT NOT NULL,
  sender_role TEXT NOT NULL CHECK(sender_role IN ('patient','consultant')),
  content TEXT NOT NULL,
  type TEXT DEFAULT 'text' CHECK(type IN ('text','image','system')),
  timestamp TEXT DEFAULT (datetime('now'))
);

CREATE TABLE medical_records (
  id TEXT PRIMARY KEY,
  room_id TEXT NOT NULL REFERENCES rooms(id),
  patient_id TEXT NOT NULL REFERENCES patients(id),
  file_name TEXT NOT NULL,
  file_url TEXT NOT NULL,
  file_type TEXT NOT NULL,
  privacy_confirmed INTEGER DEFAULT 0,
  uploaded_at TEXT DEFAULT (datetime('now'))
);

CREATE TABLE questions (
  id TEXT PRIMARY KEY,
  room_id TEXT NOT NULL REFERENCES rooms(id),
  consultant_id TEXT NOT NULL REFERENCES consultants(id),
  content TEXT NOT NULL,
  timestamp TEXT DEFAULT (datetime('now'))
);

CREATE TABLE todo_items (
  id TEXT PRIMARY KEY,
  room_id TEXT NOT NULL REFERENCES rooms(id),
  consultant_id TEXT NOT NULL REFERENCES consultants(id),
  content TEXT NOT NULL,
  completed INTEGER DEFAULT 0,
  created_at TEXT DEFAULT (datetime('now')),
  completed_at TEXT
);

CREATE TABLE privacy_consents (
  id TEXT PRIMARY KEY,
  patient_id TEXT NOT NULL REFERENCES patients(id),
  room_id TEXT NOT NULL REFERENCES rooms(id),
  confirmed_at TEXT DEFAULT (datetime('now')),
  policy_version TEXT DEFAULT '1.0'
);

CREATE INDEX idx_appointments_patient ON appointments(patient_id);
CREATE INDEX idx_appointments_consultant ON appointments(consultant_id);
CREATE INDEX idx_chat_messages_room ON chat_messages(room_id);
CREATE INDEX idx_medical_records_room ON medical_records(room_id);
CREATE INDEX idx_questions_room ON questions(room_id);
CREATE INDEX idx_todo_items_room ON todo_items(room_id);
```

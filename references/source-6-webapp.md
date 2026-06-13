# Local Design Evidence: webapp

Source path: /Users/joeslee/Projects/GitHub/persona-match/webapp
Read method: local-folder
Local paths discovered: 24
Snapshot files written: 20

## Intake Status

- Local source folder was read through bounded `od tools connectors local-design-context` intake.

## README (README.md)

```md
# webapp

React Web front-end for Persona Match. This is the current default front-end target (`webapp-first`).

The webapp consumes the backend V1 API and should not keep long-lived local mock business logic for candidates, profile claims, matching reports, gatekeeping, or result assembly.

## Local Development

Install dependencies:

```bash
pnpm install
```

Configure the backend API base URL:

```bash
cp .env.example .env.local
```

Default:

```bash
VITE_PERSONA_MATCH_API_BASE_URL=http://localhost:8000/api/v1
```

Start the backend from `backend/`:

```bash
uv run uvicorn app.main:app --reload
```

For streamed advisor responses, the webapp calls `POST /api/v1/conversations/{sessionId}/turns/stream`.

The UI consumes SSE through `fetch + ReadableStream`. Debug events are hidden unless the frontend debug toggle is enabled and the backend also allows `PERSONA_MATCH_PROFILE_AGENT_DEBUG_EVENTS_ENABLED=true` in a local/development/test environment.

Start the webapp:

```bash
pnpm run dev
```

## Validation

```bash
pnpm run lint
pnpm run build
```

```

## Source Evidence Inventory

### Product docs and manifests

Use these to understand product purpose, dependency stack, scripts, and public naming.

- package.json -> `context/local-code/webapp/files/package.json` (source)

### Theme, tokens, and styling

Extract concrete color, typography, spacing, radius, shadow, and theme-variable values from these files.

- src/index.css -> `context/local-code/webapp/files/src/index.css` (source)

### Reusable components

Use these to derive buttons, inputs, cards, dialogs, avatars, selectors, menus, and feedback states.

- src/components/assistantTextStreamer.ts -> `context/local-code/webapp/files/src/components/assistantTextStreamer.ts` (source)
- src/components/chatInteractionState.ts -> `context/local-code/webapp/files/src/components/chatInteractionState.ts` (source)
- src/components/ChatView.tsx -> `context/local-code/webapp/files/src/components/ChatView.tsx` (source)
- src/components/conversationSessionState.ts -> `context/local-code/webapp/files/src/components/conversationSessionState.ts` (source)
- src/components/ExploreView.tsx -> `context/local-code/webapp/files/src/components/ExploreView.tsx` (source)
- src/components/ProfileView.tsx -> `context/local-code/webapp/files/src/components/ProfileView.tsx` (source)
- src/components/publicCopy.ts -> `context/local-code/webapp/files/src/components/publicCopy.ts` (source)
- src/components/streamingChatState.ts -> `context/local-code/webapp/files/src/components/streamingChatState.ts` (source)

### Other design evidence

Inspect these only after the primary design evidence above has been used.

- src/App.tsx -> `context/local-code/webapp/files/src/App.tsx` (source)
- src/main.tsx -> `context/local-code/webapp/files/src/main.tsx` (source)
- AGENTS.md -> `context/local-code/webapp/files/AGENTS.md` (source)
- metadata.json -> `context/local-code/webapp/files/metadata.json` (source)
- src/api/personaMatchClient.ts -> `context/local-code/webapp/files/src/api/personaMatchClient.ts` (source)
- src/api/sseParser.ts -> `context/local-code/webapp/files/src/api/sseParser.ts` (source)
- src/auth/anonymousUser.ts -> `context/local-code/webapp/files/src/auth/anonymousUser.ts` (source)
- src/lib/utils.ts -> `context/local-code/webapp/files/src/lib/utils.ts` (source)
- tsconfig.json -> `context/local-code/webapp/files/tsconfig.json` (source)
- vite.config.ts -> `context/local-code/webapp/files/vite.config.ts` (source)


## Files Inspected

- src/index.css -> `context/local-code/webapp/files/src/index.css` (23 bytes, local-folder)
- package.json -> `context/local-code/webapp/files/package.json` (864 bytes, local-folder)
- src/components/assistantTextStreamer.ts -> `context/local-code/webapp/files/src/components/assistantTextStreamer.ts` (2100 bytes, local-folder)
- src/components/chatInteractionState.ts -> `context/local-code/webapp/files/src/components/chatInteractionState.ts` (578 bytes, local-folder)
- src/components/ChatView.tsx -> `context/local-code/webapp/files/src/components/ChatView.tsx` (30648 bytes, local-folder)
- src/components/conversationSessionState.ts -> `context/local-code/webapp/files/src/components/conversationSessionState.ts` (1387 bytes, local-folder)
- src/components/ExploreView.tsx -> `context/local-code/webapp/files/src/components/ExploreView.tsx` (11605 bytes, local-folder)
- src/components/ProfileView.tsx -> `context/local-code/webapp/files/src/components/ProfileView.tsx` (9807 bytes, local-folder)
- src/components/publicCopy.ts -> `context/local-code/webapp/files/src/components/publicCopy.ts` (13397 bytes, local-folder)
- src/components/streamingChatState.ts -> `context/local-code/webapp/files/src/components/streamingChatState.ts` (1918 bytes, local-folder)
- src/App.tsx -> `context/local-code/webapp/files/src/App.tsx` (2605 bytes, local-folder)
- src/main.tsx -> `context/local-code/webapp/files/src/main.tsx` (231 bytes, local-folder)
- AGENTS.md -> `context/local-code/webapp/files/AGENTS.md` (6026 bytes, local-folder)
- metadata.json -> `context/local-code/webapp/files/metadata.json` (279 bytes, local-folder)
- src/api/personaMatchClient.ts -> `context/local-code/webapp/files/src/api/personaMatchClient.ts` (33331 bytes, local-folder)
- src/api/sseParser.ts -> `context/local-code/webapp/files/src/api/sseParser.ts` (2091 bytes, local-folder)
- src/auth/anonymousUser.ts -> `context/local-code/webapp/files/src/auth/anonymousUser.ts` (1109 bytes, local-folder)
- src/lib/utils.ts -> `context/local-code/webapp/files/src/lib/utils.ts` (169 bytes, local-folder)
- tsconfig.json -> `context/local-code/webapp/files/tsconfig.json` (508 bytes, local-folder)
- vite.config.ts -> `context/local-code/webapp/files/vite.config.ts` (705 bytes, local-folder)

## Design-Relevant Excerpts

### src/index.css

```css
@import "tailwindcss";

```

### package.json

```json
{
  "name": "react-example",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite --port=3000 --host=0.0.0.0",
    "build": "vite build",
    "preview": "vite preview",
    "clean": "rm -rf dist",
    "lint": "tsc --noEmit"
  },
  "dependencies": {
    "@google/genai": "^1.29.0",
    "@tailwindcss/vite": "^4.1.14",
    "@vitejs/plugin-react": "^5.0.4",
    "clsx": "^2.1.1",
    "dotenv": "^17.2.3",
    "express": "^4.21.2",
    "lucide-react": "^0.546.0",
    "motion": "^12.23.24",
    "react": "^19.0.0",
    "react-dom": "^19.0.0",
    "tailwind-merge": "^3.6.0",
    "vite": "^6.2.0"
  },
  "devDependencies": {
    "@types/express": "^4.17.21",
    "@types/node": "^22.14.0",
    "autoprefixer": "^10.4.21",
    "tailwindcss": "^4.1.14",
    "tsx": "^4.21.0",
    "typescript": "~5.8.2",
    "vite": "^6.2.0"
  }
}

```

### src/components/assistantTextStreamer.ts

```ts
type TimerId = number | ReturnType<typeof setTimeout>;

type AssistantTextStreamerOptions = {
  delayMs?: number;
  onDelta: (text: string) => void;
  onComplete: (text: string) => void;
  setTimer?: (callback: () => void, delayMs: number) => TimerId;
  clearTimer?: (timerId: TimerId) => void;
};

export class AssistantTextStreamer {
  private readonly delayMs: number;
  private readonly onDelta: (text: string) => void;
  private readonly onComplete: (text: string) => void;
  private readonly setTimer: (callback: () => void, delayMs: number) => TimerId;
  private readonly clearTimer: (timerId: TimerId) => void;
  private queue: string[] = [];
  private timerId: TimerId | null = null;
  private completedText: string | null = null;

  constructor(options: AssistantTextStreamerOptions) {
    this.delayMs = options.delayMs ?? 18;
    this.onDelta = options.onDelta;
    this.onComplete = options.onComplete;
    this.setTimer = options.setTimer ?? ((callback, delayMs) => setTimeout(callback, delayMs));
    this.clearTimer = options.clearTimer ?? ((timerId) => clearTimeout(timerId));
  }

  enqueueDelta(text: string) {
    if (!text) {
      return;
    }
    this.queue.push(...Array.from(text));
    this.scheduleNextTick();
  }

  complete(text: string) {
    this.completedText = text;
    this.scheduleNextTick();
  }

  cancel() {
    if (this.timerId !== null) {
      this.clearTimer(this.timerId);
    }
    this.timerId = null;
    this.queue = [];
    this.completedText = null;
  }

  private scheduleNextTick() {
    if (this.timerId !== null) {
      return;
    }
    if (this.queue.length === 0) {
      this.flushCompletion();
      return;
    }
    this.timerId = this.setTimer(() => this.tick(), this.delayMs);
  }

  private tick() {
    this.timerId = null;
    const next = this.queue.shift();
    if (next) {
      this.onDelta(next);
    }
    this.scheduleNextTick();
  }

  private flushCompletion() {
    if (this.completedText === null) {
      return;
    }
    const text = this.completedText;
    this.completedText = null;
    this.onComplete(text);
  }
}

```

### src/components/chatInteractionState.ts

```ts
import type { NextInteractionView } from '../api/personaMatchClient';

export function canAnswerInteraction(interaction: NextInteractionView | null) {
  return interaction?.stepType !== 'recommend';
}

export function canOfferStructuredPressureAnswer(interaction: NextInteractionView | null) {
  return interaction?.sourceType === 'question_bank' && canAnswerInteraction(interaction);
}

export function shouldShowStructuredPressureAnswer(
  interaction: NextInteractionView | null,
  expanded: boolean,
) {
  return expanded && canOfferStructuredPressureAnswer(interaction);
}

```

### src/components/ChatView.tsx

```tsx
import { useEffect, useRef, useState } from 'react';
import type { ChangeEvent } from 'react';
import { Bot, Check, GripVertical, ListChecks, Send, Sparkles, User, X } from 'lucide-react';
import { motion } from 'motion/react';
import {
  PersonaMatchApiError,
  normalizeConversationTurnGraphTrace,
  personaMatchClient,
  type ConversationSessionDetailView,
  type ConversationTranscriptTurnView,
  type ConversationTurnGraphTraceView,
  type NextInteractionView,
  type ReadinessView,
  type SceneView,
} from '../api/personaMatchClient';
import { getAnonymousUserId } from '../auth/anonymousUser';
import {
  canAnswerInteraction,
  canOfferStructuredPressureAnswer,
  shouldShowStructuredPressureAnswer,
} from './chatInteractionState';
import { AssistantTextStreamer } from './assistantTextStreamer';
import {
  clearConversationSessionPointer,
  loadConversationSessionPointer,
  saveConversationSessionPointer,
} from './conversationSessionState';
import { conversationGraphTraceCopy, turnRecoveryStatusCopy } from './publicCopy';
import {
  applyAssistantCompleted,
  applyAssistantFailure,
  applyAssistantRecoveryPrompt,
  applyAssistantStatus,
  appendAssistantDelta,
  createAssistantPlaceholder,
  createUserMessage,
  type ChatMessage,
} from './streamingChatState';

type Message = ChatMessage;

const MAX_DEBUG_EVENTS = 20;

export function ChatView() {
  const debugUiAvailable = isLocalDebugUi();
  const [messages, setMessages] = useState<Message[]>([]);
  const [scenarios, setScenarios] = useState<SceneView[]>([]);
  const [scenarioId, setScenarioId] = useState('close_relationship');
  const [sessionId, setSessionId] = useState('');
  const [nextInteraction, setNextInteraction] = useState<NextInteractionView | null>(null);
  const [readiness, setReadiness] = useState<ReadinessView | null>(null);
  const [input, setInput] = useState('');
  const [isSending, setIsSending] = useState(false);
  const [connectionNotice, setConnectionNotice] = useState('');
  const [graphTrace, setGraphTrace] = useState<ConversationTurnGraphTraceView | null>(null);
  const [debugEnabled, setDebugEnabled] = useState(false);
  const [debugEvents, setDebugEvents] = useState<Array<{ event: string; data: unknown }>>([]);
  const [structuredAnswer, setStructuredAnswer] = useState(() => defaultStructuredAnswer());
  const [structuredAnswerExpanded, setStructuredAnswerExpanded] = useState(fa
...
```

### src/components/conversationSessionState.ts

```ts
const STORAGE_KEY = 'persona-match-conversation-session';

export type ConversationSessionPointer = {
  userId: string;
  scenarioId: string;
  sessionId: string;
  pendingClientTurnId?: string;
};

export function loadConversationSessionPointer(
  storage: Storage = globalThis.localStorage,
): ConversationSessionPointer | null {
  try {
    const raw = storage.getItem(STORAGE_KEY);
    if (!raw) {
      return null;
    }
    const parsed = JSON.parse(raw) as Partial<ConversationSessionPointer>;
    if (
      typeof parsed.userId !== 'string'
      || typeof parsed.scenarioId !== 'string'
      || typeof parsed.sessionId !== 'string'
    ) {
      storage.removeItem(STORAGE_KEY);
      return null;
    }
    return {
      userId: parsed.userId,
      scenarioId: parsed.scenarioId,
      sessionId: parsed.sessionId,
      pendingClientTurnId: typeof parsed.pendingClientTurnId === 'string'
        ? parsed.pendingClientTurnId
        : undefined,
    };
  } catch {
    storage.removeItem(STORAGE_KEY);
    return null;
  }
}

export function saveConversationSessionPointer(
  pointer: ConversationSessionPointer,
  storage: Storage = globalThis.localStorage,
): void {
  storage.setItem(STORAGE_KEY, JSON.stringify(pointer));
}

export function clearConversationSessionPointer(
  storage: Storage = globalThis.localStorage,
): void {
  storage.removeItem(STORAGE_KEY);
}

```

### src/components/ExploreView.tsx

```tsx
import { useEffect, useState } from 'react';
import { Briefcase, CheckCircle2, Heart, RefreshCw, UserCircle } from 'lucide-react';
import { motion } from 'motion/react';
import {
  personaMatchClient,
  type CandidateView,
  type MatchingReportView,
} from '../api/personaMatchClient';
import { getAnonymousUserId } from '../auth/anonymousUser';
import {
  feedbackRecapCopy,
  matchCheckStatusCopy,
  matchPredictionProgressCopy,
  safeCandidateSummary,
  safeReportSummary,
  sanitizeMatchExplanation,
} from './publicCopy';

export function ExploreView() {
  const [candidates, setCandidates] = useState<CandidateView[]>([]);
  const [report, setReport] = useState<MatchingReportView | null>(null);
  const [connectionNotice, setConnectionNotice] = useState('');
  const [isLoading, setIsLoading] = useState(false);

  useEffect(() => {
    loadMatches();
  }, []);

  async function loadMatches() {
    setIsLoading(true);
    setReport(null);
    try {
      const result = await personaMatchClient.getMatches(getAnonymousUserId());
      setCandidates(result.candidates || []);
      setConnectionNotice('');
    } catch {
      setConnectionNotice('暂时无法读取候选，请稍后重试。');
    } finally {
      setIsLoading(false);
    }
  }

  async function openReport(reportId: string) {
    try {
      setReport(await personaMatchClient.getReport(reportId));
      setConnectionNotice('');
    } catch {
      setConnectionNotice('暂时无法读取报告。');
    }
  }

  async function sendFeedback(feedbackTargetId: string, action = '继续验证') {
    try {
      await personaMatchClient.submitFeedback(
        getAnonymousUserId(),
        feedbackTargetId,
        action,
        'webapp 探索匹配反馈',
      );
      setConnectionNotice('反馈已记录。');
    } catch {
      setConnectionNotice('反馈暂未提交。');
    }
  }

  return (
    <div className="flex flex-col h-full bg-slate-50">
      <header className="px-5 py-4 flex items-center justify-between sticky top-0 bg-slate-50/90 backdrop-blur z-10">
        <div>
          <h1 className="font-semibold text-slate-800 text-lg">匹配预览</h1>
          <p className="text-[10px] text-slate-400 mt-0.5">先看少量候选，再决定是否继续验证</p>
        </div>
        <button
          onClick={loadMatches}
          disabled={isLoading}
          className="w-8 h-8 rounded-full bg-white shadow-sm flex items-center justify-center text-slate-500 hover:text-[#B9822D] transition-colors"
          title="刷新候选"
...
```

### src/components/ProfileView.tsx

```tsx
import { useEffect, useState } from 'react';
import { Activity, CheckCircle2, Download, RefreshCw, ShieldAlert, Sparkles, Target, Trash2 } from 'lucide-react';
import { motion } from 'motion/react';
import {
  personaMatchClient,
  type ProfileView as ProfileViewModel,
  type UserDataExportView,
} from '../api/personaMatchClient';
import { getAnonymousUserId } from '../auth/anonymousUser';
import {
  profileBoundaryCopy,
  profileEvidenceCardCopy,
  profilePreferenceCopy,
  profileProgressCopy,
  userDataExportCopy,
} from './publicCopy';

export function ProfileView() {
  const [profile, setProfile] = useState<ProfileViewModel | null>(null);
  const [dataExport, setDataExport] = useState<UserDataExportView | null>(null);
  const [connectionNotice, setConnectionNotice] = useState('');
  const [isLoading, setIsLoading] = useState(false);
  const [isLifecycleBusy, setIsLifecycleBusy] = useState(false);
  const [deleteConfirmArmed, setDeleteConfirmArmed] = useState(false);

  useEffect(() => {
    loadProfile();
  }, []);

  async function loadProfile() {
    setIsLoading(true);
    try {
      setProfile(await personaMatchClient.getProfile(getAnonymousUserId()));
      setConnectionNotice('');
    } catch {
      setConnectionNotice('暂时无法读取采集进展，请稍后重试。');
    } finally {
      setIsLoading(false);
    }
  }

  const progressLines = profileProgressCopy(profile);
  const preferenceLines = profilePreferenceCopy(profile);
  const boundaryLines = profileBoundaryCopy(profile);
  const dataBoundaryLines = userDataExportCopy(dataExport);

  async function exportDataSummary() {
    setIsLifecycleBusy(true);
    setDeleteConfirmArmed(false);
    try {
      const exported = await personaMatchClient.exportUserData(getAnonymousUserId());
      setDataExport(exported);
      setConnectionNotice('已读取这组匿名数据的公开安全摘要。');
    } catch {
      setConnectionNotice('暂时无法导出数据摘要，请稍后重试。');
    } finally {
      setIsLifecycleBusy(false);
    }
  }

  async function deleteData() {
    if (!deleteConfirmArmed) {
      setDeleteConfirmArmed(true);
      setConnectionNotice('再次点击删除按钮后，会清理当前匿名用户下的测试数据。');
      return;
    }
    setIsLifecycleBusy(true);
    try {
      const result = await personaMatchClient.deleteUserData(getAnonymousUserId());
      setDataExport(null);
      setProfile(null);
      setConnectionNotice(`已提交删除请求：清理 ${result.deleted.conversation ?? 0} 条会话相关记录。`);
      setD
...
```

### src/components/publicCopy.ts

```ts
import type {
  CandidateView,
  ConversationTurnGraphTraceView,
  FeedbackRecapView,
  LatestTurnStatusView,
  MatchCheckView,
  MatchPredictionView,
  MatchingReportView,
  ProfileEvidenceCardView,
  ProfileView,
  UserDataExportView,
} from '../api/personaMatchClient';

export type CandidatePublicSummary = {
  displayCode: string;
  fitBandLabel: string;
  fitSummary: string;
  verificationQuestions: string[];
  verificationNote: string;
};

export type ReportPublicSummary = {
  boundaryNotice: string;
  fitSummary: string;
  evidenceNotes: string[];
  riskNotes: string[];
  verificationQuestions: string[];
  nextActions: string[];
  feedbackOptions: string[];
};

const READINESS_LABELS: Record<string, string> = {
  insufficient: '证据还不够',
  exploratory: '正在补充',
  ready: '可以进入候选验证',
  strong: '信息较充分',
};

const DIMENSION_COPY: Record<string, string> = {
  relationship_goal: '关系期待',
  conflict_repair: '冲突后的修复方式',
  intimacy_boundary: '亲密边界',
  money_boundary: '金钱边界',
  life_planning: '长期生活规划',
  responsibility_boundary: '责任分配',
  communication_style: '沟通方式',
  trust_boundary: '信任边界',
};

const FIT_BAND_LABELS: Record<string, string> = {
  high: '值得优先了解',
  medium: '适合先验证',
  low: '需要谨慎判断',
};

const INTERNAL_REPORT_PATTERNS = [
  /claim/i,
  /fixture/i,
  /画像版本/,
  /profile[_\s-]?version/i,
  /^[a-z][a-z0-9_]*:[a-z0-9_:-]+$/i,
  /^[a-z][a-z0-9_]*$/i,
];

const REPORT_REASON_COPY: Record<string, string> = {
  hard_gate_unknown: '关键边界还没有确认，建议先验证后再深入判断。',
  viewer_embedding_needs_review: '当前信息存在不一致，需要先通过对话澄清。',
  gates_passed: '目前没有发现需要优先拦截的边界问题。',
};

export function profileProgressCopy(profile: ProfileView | null | undefined): string[] {
  if (!profile) {
    return ['暂时还没有读取到采集进展。'];
  }

  const lines = [
    `${readinessLabel(profile.readiness?.state)}。`,
    profileSignalCount(profile) > 0
      ? `已形成 ${profileSignalCount(profile)} 条可复盘线索，后续推荐会继续以证据完整性为准。`
      : '还没有形成可复盘线索，请先完成一轮顾问对话。',
  ];

  const missingTopics = publicDimensionList(profile.readiness?.missingSlots);
  if (missingTopics.length > 0) {
    lines.unshift(`正在补充${missingTopics.join('、')}。`);
  }

  if (profile.readiness?.needsUserReview) {
    lines.push('有些信息还需要通过后续对话继续确认。');
  }

  if (profile.readiness?.state === 'ready' || profile.readiness?.state === 'strong') {
    lines.push('画像会继续逐步显形，候选验证仍以可复盘线索和不确定性为准。');
  }

  return lines;
}

export function profilePreferenceCopy(profile: P
...
```

### src/components/streamingChatState.ts

```ts
export type ChatMessage = {
  id: string;
  sender: 'assistant' | 'user' | 'signal' | 'notice' | 'debug';
  text: string;
  meta?: string;
};

export function createUserMessage(id: string, text: string): ChatMessage {
  return { id, sender: 'user', text };
}

export function createAssistantPlaceholder(id: string): ChatMessage {
  return { id, sender: 'assistant', text: '', meta: '正在分析你的回答' };
}

export function applyAssistantStatus(messages: ChatMessage[], messageId: string, label: string): ChatMessage[] {
  return messages.map((message) => (
    message.id === messageId && message.meta !== '正在回复'
      ? { ...message, text: label, meta: label }
      : message
  ));
}

export function appendAssistantDelta(messages: ChatMessage[], messageId: string, text: string): ChatMessage[] {
  return messages.map((message) => {
    if (message.id !== messageId) {
      return message;
    }
    const shouldReplaceWaitingText = Boolean(message.meta && message.text === message.meta);
    return {
      ...message,
      text: shouldReplaceWaitingText ? text : `${message.text}${text}`,
      meta: '正在回复',
    };
  });
}

export function applyAssistantCompleted(messages: ChatMessage[], messageId: string, text: string): ChatMessage[] {
  return messages.map((message) => (
    message.id === messageId ? { ...message, text, meta: undefined } : message
  ));
}

export function applyAssistantFailure(messages: ChatMessage[], messageId: string, userMessage: string): ChatMessage[] {
  return messages.map((message) => (
    message.id === messageId ? { ...message, text: userMessage, meta: '发送中断' } : message
  ));
}

export function applyAssistantRecoveryPrompt(
  messages: ChatMessage[],
  messageId: string,
  text: string,
  meta?: string,
): ChatMessage[] {
  return messages.map((message) => (
    message.id === messageId ? { ...message, text, meta } : message
  ));
}

```

### src/App.tsx

```tsx
/**
 * @license
 * SPDX-License-Identifier: Apache-2.0
 */
import { useState } from 'react';
import { MessageSquareText, Users, UserCircle2 } from 'lucide-react';
import { ChatView } from './components/ChatView';
import { ExploreView } from './components/ExploreView';
import { ProfileView } from './components/ProfileView';

export default function App() {
  const [activeTab, setActiveTab] = useState<'chat' | 'explore' | 'profile'>('chat');

  return (
    <div className="flex justify-center bg-gray-50 min-h-screen text-slate-900 font-sans">
      <div className="w-full max-w-md bg-white h-[100dvh] flex flex-col relative sm:border-x sm:shadow-2xl overflow-hidden">
        {/* Main Content Area */}
        <main className="flex-1 overflow-y-auto w-full flex flex-col bg-slate-50/50">
          {activeTab === 'chat' && <ChatView />}
          {activeTab === 'explore' && <ExploreView />}
          {activeTab === 'profile' && <ProfileView />}
        </main>

        {/* Bottom Navigation */}
        <nav className="border-t border-slate-200 bg-white/80 backdrop-blur-md pb-safe">
          <div className="flex h-16 items-center justify-around px-4">
            <button 
              onClick={() => setActiveTab('chat')}
              className={`flex flex-col items-center justify-center w-20 space-y-1 transition-colors ${activeTab === 'chat' ? 'text-[#B9822D]' : 'text-[#5E6470] hover:text-[#181A20]'}`}
            >
              <MessageSquareText size={24} strokeWidth={activeTab === 'chat' ? 2.5 : 2} />
              <span className="text-[10px] font-medium">AI 沟通</span>
            </button>
            <button 
              onClick={() => setActiveTab('explore')}
              className={`flex flex-col items-center justify-center w-20 space-y-1 transition-colors ${activeTab === 'explore' ? 'text-[#B9822D]' : 'text-[#5E6470] hover:text-[#181A20]'}`}
            >
              <Users size={24} strokeWidth={activeTab === 'explore' ? 2.5 : 2} />
              <span className="text-[10px] font-medium">探索匹配</span>
            </button>
            <button 
              onClick={() => setActiveTab('profile')}
              className={`flex flex-col items-center justify-center w-20 space-y-1 transition-colors ${activeTab === 'profile' ? 'text-[#B9822D]' : 'text-[#5E6470] hover:text-[#181A20]'}`}
            >
              <UserCircle2 size={24} strokeWidth={active
...
```

### src/main.tsx

```tsx
import {StrictMode} from 'react';
import {createRoot} from 'react-dom/client';
import App from './App.tsx';
import './index.css';

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <App />
  </StrictMode>,
);

```


## Next Design-System Work

- Use these local source paths and snapshots as evidence before writing `DESIGN.md`.
- Convert the inventory above into a Claude Design-style package: `README.md`, `SKILL.md`, `colors_and_type.css`, `preview/colors-*`, `preview/typography-specimens.html`, `preview/spacing-*`, `preview/components-*`, `preview/brand-assets.html`, `ui_kits/app/`, and preserved `assets/`, `build/`, or `fonts/` when evidence exists.
- `ui_kits/app/index.html` must be a browser-reviewable component entry: load `../../colors_and_type.css`, load or import at least three files from `ui_kits/app/components/`, and mount the composed UI through ReactDOM/Babel or compiled browser-ready JavaScript. Do not duplicate a static HTML mock when modular component files exist.
- `ui_kits/app/components/App.jsx` (or equivalent app shell) must compose source-backed role components such as Sidebar, AssistantsList, ChatArea, InputBar, and MessageBubble, not merely list their filenames.
- Claude-style UI-kit entry skeleton for direct JSX kits:
  - `<script src="https://unpkg.com/react@18.3.1/umd/react.development.js"></script>`
  - `<script src="https://unpkg.com/react-dom@18.3.1/umd/react-dom.development.js"></script>`
  - `<script src="https://unpkg.com/@babel/standalone@7.29.0/babel.min.js"></script>`
  - `<link rel="stylesheet" href="../../colors_and_type.css">`
  - `<div id="root"></div>`
  - Load role components from `components/*.jsx` with `<script type="text/babel" src="components/ComponentName.jsx"></script>`.
  - Mount with `const { App } = window; const root = ReactDOM.createRoot(document.getElementById("root")); root.render(<App />);`.
- Preserve at least three high-signal source examples outside `context/` under `source_examples/` when reusable component snapshots exist, so future agents can compare generated components against original source structure.
- When a captured asset path begins with `build/`, copy the snapshot back into a root `build/` path with its original filename, such as `context/.../files/build/icon.png` -> `build/icon.png`. Do not satisfy build/runtime icon evidence by only renaming those files into `assets/`.
- Make `preview/brand-assets.html` visibly load preserved asset files from `assets/` or `build/`; do not redraw captured logos/icons as inline placeholders.
- Extract concrete colors, typography, spacing, radius, component behavior, assets, and product tone only when supported by inspected files.
- If evidence is missing or ambiguous, mark that uncertainty instead of inventing tokens.

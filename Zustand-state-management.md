# Zustand 상태 관리 완벽 가이드

---

## 핵심 개념

### 1. Store 생성

```typescript
import { create } from 'zustand';

interface BearState {
  bears: number;
  increase: () => void;
  decrease: () => void;
  reset: () => void;
}

const useBearStore = create<BearState>((set) => ({
  // 상태
  bears: 0,

  // 액션
  increase: () => set((state) => ({ bears: state.bears + 1 })),
  decrease: () => set((state) => ({ bears: state.bears - 1 })),
  reset: () => set({ bears: 0 }),
}));
```

### 2. Store 사용

```typescript
function BearCounter() {
  // 전체 store 구독
  const { bears, increase } = useBearStore();

  return (
    <div>
      <h1>{bears} bears</h1>
      <button onClick={increase}>Add bear</button>
    </div>
  );
}
```

### 3. Selector로 최적화

```typescript
function BearCounter() {
  // bears만 구독 (increase 변경 시 리렌더링 안 됨)
  const bears = useBearStore((state) => state.bears);
  const increase = useBearStore((state) => state.increase);

  return (
    <div>
      <h1>{bears} bears</h1>
      <button onClick={increase}>Add bear</button>
    </div>
  );
}
```

### 4. 비동기 액션

```typescript
const useUserStore = create<UserState>((set, get) => ({
  user: null,
  loading: false,

  fetchUser: async (id: string) => {
    set({ loading: true });

    try {
      const response = await fetch(`/api/users/${id}`);
      const user = await response.json();
      set({ user, loading: false });
    } catch (error) {
      set({ loading: false });
      console.error(error);
    }
  },
}));
```

### 5. Get으로 현재 상태 접근

```typescript
const useStore = create((set, get) => ({
  count: 0,

  // get()으로 현재 상태 읽기
  logCount: () => {
    console.log(get().count);
  },

  // 현재 상태 기반 로직
  incrementIfLessThan10: () => {
    const currentCount = get().count;
    if (currentCount < 10) {
      set({ count: currentCount + 1 });
    }
  },
}));
```

---

## Persist Middleware

### 기본 사용법

```typescript
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

const useStore = create(
  persist(
    (set) => ({
      count: 0,
      increment: () => set((state) => ({ count: state.count + 1 })),
    }),
    {
      name: 'my-storage-key', // localStorage key
    }
  )
);
```

### Partialize (선택적 저장)

```typescript
const useStore = create(
  persist(
    (set) => ({
      // 상태
      user: null,
      token: 'secret-token',
      theme: 'dark',

      // 액션
      login: (user) => set({ user }),
      logout: () => set({ user: null }),
    }),
    {
      name: 'user-storage',

      // token은 localStorage에 저장하지 않음
      partialize: (state) => ({
        user: state.user,
        theme: state.theme,
        // token 제외
      }),
    }
  )
);
```

### onRehydrateStorage (복원 후 콜백)

```typescript
const useStore = create(
  persist(
    (set) => ({
      session: null,
      needsResume: false,

      startSession: (id) => set({ session: id }),
      confirmResume: () => set({ needsResume: false }),
    }),
    {
      name: 'session-storage',

      // localStorage에서 복원된 후 실행
      onRehydrateStorage: () => (state) => {
        console.log('복원 시작');

        if (state) {
          // 진행 중인 세션이 있으면 이어하기 필요
          if (state.session) {
            state.needsResume = true;
          }

          console.log('복원 완료:', state);
        }
      },
    }
  )
);
```

### Storage 커스터마이징

```typescript
import { persist, createJSONStorage } from 'zustand/middleware';

// sessionStorage 사용
const useStore = create(
  persist(
    (set) => ({ ... }),
    {
      name: 'session-key',
      storage: createJSONStorage(() => sessionStorage),
    }
  )
);

// 커스텀 storage (예: IndexedDB, AsyncStorage)
const customStorage = {
  getItem: async (name: string) => {
    const value = await db.get(name);
    return value || null;
  },
  setItem: async (name: string, value: string) => {
    await db.set(name, value);
  },
  removeItem: async (name: string) => {
    await db.delete(name);
  },
};

const useStore = create(
  persist(
    (set) => ({ ... }),
    {
      name: 'db-key',
      storage: createJSONStorage(() => customStorage),
    }
  )
);
```

---

## 실전 패턴

### 1. Slice Pattern (큰 Store 분리)

```typescript
// slices/userSlice.ts
export const createUserSlice = (set, get) => ({
  user: null,
  login: (user) => set({ user }),
  logout: () => set({ user: null }),
});

// slices/cartSlice.ts
export const createCartSlice = (set, get) => ({
  items: [],
  addItem: (item) =>
    set((state) => ({
      items: [...state.items, item],
    })),
  removeItem: (id) =>
    set((state) => ({
      items: state.items.filter((item) => item.id !== id),
    })),
});

// store.ts
import { create } from 'zustand';
import { createUserSlice } from './slices/userSlice';
import { createCartSlice } from './slices/cartSlice';

export const useStore = create((set, get) => ({
  ...createUserSlice(set, get),
  ...createCartSlice(set, get),
}));
```

### 2. Reset Pattern

```typescript
const initialState = {
  count: 0,
  user: null,
};

const useStore = create((set) => ({
  ...initialState,

  increment: () => set((state) => ({ count: state.count + 1 })),
  setUser: (user) => set({ user }),

  // 모든 상태 초기화
  reset: () => set(initialState),
}));
```

### 3. Computed Values (파생 상태)

```typescript
const useStore = create((set, get) => ({
  items: [],

  addItem: (item) =>
    set((state) => ({
      items: [...state.items, item],
    })),

  // Computed value (함수로 구현)
  getTotalPrice: () => {
    return get().items.reduce((sum, item) => sum + item.price, 0);
  },
}));

// 사용
function Cart() {
  const items = useStore((state) => state.items);
  const getTotalPrice = useStore((state) => state.getTotalPrice);

  return <div>Total: ${getTotalPrice()}</div>;
}
```

### 4. Middleware 조합

```typescript
import { create } from 'zustand';
import { persist, devtools } from 'zustand/middleware';

const useStore = create(
  devtools(
    persist(
      (set) => ({
        count: 0,
        increment: () => set((state) => ({ count: state.count + 1 })),
      }),
      {
        name: 'counter-storage',
      }
    ),
    { name: 'CounterStore' }
  )
);
```

---

## 성능 최적화

### 1. Selector 최적화

**❌ 나쁜 예: 전체 store 구독**

```typescript
function Component() {
  const { user, cart, settings } = useStore();

  // user만 사용하는데 cart, settings 변경에도 리렌더링됨
  return <div>{user?.name}</div>;
}
```

**✅ 좋은 예: 필요한 것만 구독**

```typescript
function Component() {
  const userName = useStore((state) => state.user?.name);

  // user.name 변경 시에만 리렌더링
  return <div>{userName}</div>;
}
```

### 2. Shallow 비교

```typescript
import { shallow } from 'zustand/shallow';

// 여러 값을 구독하되 shallow 비교
function Component() {
  const { user, theme } = useStore((state) => ({ user: state.user, theme: state.theme }), shallow);

  // user 또는 theme 객체 참조가 변경될 때만 리렌더링
  return <div>{user?.name}</div>;
}
```

### 3. 불변성 유지

**❌ 나쁜 예: 직접 수정**

```typescript
const useStore = create((set) => ({
  items: [],

  addItem: (item) =>
    set((state) => {
      state.items.push(item); // ❌ 직접 수정
      return { items: state.items };
    }),
}));
```

**✅ 좋은 예: 새 객체 생성**

```typescript
const useStore = create((set) => ({
  items: [],

  addItem: (item) =>
    set((state) => ({
      items: [...state.items, item], // ✅ 새 배열 생성
    })),
}));
```

---

## Best Practices

### 1. Store 분리

```typescript
// ❌ 하나의 거대한 store
const useStore = create((set) => ({
  user: null,
  cart: [],
  theme: 'dark',
  notifications: [],
  // ... 100개 이상의 필드
}));

// ✅ 도메인별로 분리
const useUserStore = create((set) => ({ ... }));
const useCartStore = create((set) => ({ ... }));
const useThemeStore = create((set) => ({ ... }));
```

### 2. Actions만 export

```typescript
// ❌ 상태와 액션 모두 구독
function Component() {
  const { count, increment } = useStore();
  return <button onClick={increment}>{count}</button>;
}

// ✅ 상태와 액션 분리 구독
function Component() {
  const count = useStore((state) => state.count);
  const increment = useStore((state) => state.increment);
  return <button onClick={increment}>{count}</button>;
}
```

### 3. 타입 안정성

```typescript
// ✅ TypeScript 타입 명시
interface StoreState {
  count: number;
  user: User | null;
  increment: () => void;
  setUser: (user: User) => void;
}

const useStore = create<StoreState>((set) => ({
  count: 0,
  user: null,
  increment: () => set((state) => ({ count: state.count + 1 })),
  setUser: (user) => set({ user }),
}));
```

---

## 실전 예제: 테스트 참여 Store

```typescript
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

interface TestParticipateState {
  // 상태
  currentStep: 'start' | 'mission' | 'feedback' | 'complete';
  currentMissionIndex: number;
  currentMissionState: 'ready' | 'recording' | 'completed' | 'feedback';
  missionResults: MissionResult[];
  participantId?: string;
  needsResume: boolean;

  // 액션
  startTest: (participantId: string) => void;
  setMissionState: (state: MissionState) => void;
  completeMission: (result: MissionResult) => void;
  submitFeedback: (feedback: string) => void;
  confirmResume: () => void;
  clearSession: () => void;
}

export const useTestParticipateStore = create<TestParticipateState>()(
  persist(
    (set, get) => ({
      // 초기 상태
      currentStep: 'start',
      currentMissionIndex: 0,
      currentMissionState: 'ready',
      missionResults: [],
      needsResume: false,

      // 액션 구현
      startTest: (participantId) => {
        set({
          currentStep: 'mission',
          currentMissionIndex: 0,
          currentMissionState: 'ready',
          participantId,
          needsResume: false,
        });
      },

      setMissionState: (state) => {
        set({ currentMissionState: state });
      },

      completeMission: (result) => {
        const { missionResults, currentMissionIndex } = get();
        const totalMissions = 2; // TODO: 동적으로 가져오기

        if (currentMissionIndex < totalMissions - 1) {
          // 다음 미션으로
          set({
            missionResults: [...missionResults, result],
            currentMissionIndex: currentMissionIndex + 1,
            currentMissionState: 'ready',
          });
        } else {
          // 피드백 단계로
          set({
            missionResults: [...missionResults, result],
            currentStep: 'feedback',
          });
        }
      },

      submitFeedback: (feedback) => {
        set({
          overallFeedback: feedback,
          currentStep: 'complete',
        });
      },

      confirmResume: () => {
        set({ needsResume: false });
      },

      clearSession: () => {
        set({
          currentStep: 'start',
          currentMissionIndex: 0,
          currentMissionState: 'ready',
          missionResults: [],
          participantId: undefined,
          needsResume: false,
        });
      },
    }),
    {
      name: 'test-participate-storage',

      // 저장할 필드만 선택
      partialize: (state) => ({
        currentStep: state.currentStep,
        currentMissionIndex: state.currentMissionIndex,
        currentMissionState: state.currentMissionState,
        missionResults: state.missionResults,
        participantId: state.participantId,
      }),

      // localStorage 복원 후 실행
      onRehydrateStorage: () => (state) => {
        if (state) {
          const hasProgress = state.currentStep !== 'start' && state.currentStep !== 'complete' && state.participantId;

          if (hasProgress) {
            state.needsResume = true;
          }
        }
      },
    }
  )
);
```

---

## 참고 자료

- [Zustand 공식 문서](https://github.com/pmndrs/zustand)
- [Zustand vs Redux](https://blog.logrocket.com/zustand-vs-redux/)
- [React State Management in 2024](https://www.youtube.com/watch?v=hdZwvEFw3xE)

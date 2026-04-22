\# React 核心库 API 文档（含示例）

当前 React 版本： 19.3.0



\## 一、基础组件与工具

\### 1. 元素创建与操作 createElement

创建 React 元素的核心函数（JSX 会被编译为它）



```

// JSX 写法

const element = <div 

className="container">Hello</div>;



// 等价的 createElement 写法

const element = React.createElement(

  'div',

  { className: 'container' },

  'Hello'

);

```

用途 ：创建单个 React 元素，JSX 语法在编译时会被转换为 createElement 调用。

&#x20;cloneElement

克隆并返回新的 React 元素，可覆盖 props



```

function App() {

  const child = <button>Click</

  button>;

  // 克隆元素并添加 onClick 事件

  const clonedChild = React.

  cloneElement(child, {

    onClick: () => console.log

    ('clicked')

  });

  return <div>{clonedChild}</div>;

}

```

用途 ：克隆现有元素并修改其属性，常用于高阶组件和组件封装。



\### 2. 引用与转发 createRef

创建一个 ref 对象，用于访问 DOM 节点或组件实例



```

class MyComponent extends React.

Component {

  inputRef = React.createRef();

  

  focusInput = () => {

    this.inputRef.current.focus();

  };

  

  render() {

    return (

      <div>

        <input ref={this.inputRef} /

        >

        <button onClick={this.

        focusInput}>Focus</button>

      </div>

    );

  }

}

```

用途 ：在类组件中创建引用，访问 DOM 节点或子组件实例。

&#x20;forwardRef

允许组件向其子组件转发 ref



```

// 被转发 ref 的组件

const FancyButton = React.forwardRef

((props, ref) => (

  <button ref={ref} 

  className="fancy-button" {...

  props}>

    {props.children}

  </button>

));



// 使用

function App() {

  const buttonRef = React.useRef

  (null);

  

  return (

    <FancyButton ref={buttonRef}>

      Click me

    </FancyButton>

  );

}

```

用途 ：允许父组件访问子组件的 DOM 节点，常用于组件库和可复用组件。



\### 3. 性能优化与懒加载 lazy

懒加载组件，用于代码分割，配合 Suspense 使用



```

// 懒加载组件

const LazyComponent = React.lazy(() 

=> import('./LazyComponent'));



function App() {

  return (

    <React.Suspense fallback=

    {<div>Loading...</div>}>

      <LazyComponent />

    </React.Suspense>

  );

}

```

用途 ：实现代码分割，延迟加载非关键组件，减少初始 bundle 大小。

&#x20;memo

高阶组件，对组件进行浅比较优化，避免不必要重渲染



```

// 被 memo 包装的组件

const MemoizedComponent = React.memo

(({ count }) => {

  console.log('渲染中...'); // 只有 

  count 变化时才会执行

  return <div>Count: {count}</div>;

});



function App() {

  const \[count, setCount] = React.

  useState(0);

  const \[other, setOther] = React.

  useState(0);

  

  return (

    <div>

      <MemoizedComponent count=

      {count} />

      <button onClick={() => 

      setCount(c => c + 1)}>更新 

      count</button>

      <button onClick={() => 

      setOther(o => o + 1)}>更新 

      other（不触发重渲染）</button>

    </div>

  );

}

```

用途 ：优化组件渲染性能，当 props 不变时跳过重新渲染。



\## 二、Hooks（React 16.8+）

\### 1. 基础 Hooks useState

在函数组件中添加状态管理



```

function Counter() {

  const \[count, setCount] = React.

  useState(0);

  

  return (

    <div>

      <p>Count: {count}</p>

      <button onClick={() => 

      setCount(count + 1)}>增加</

      button>

    </div>

  );

}

```

用途 ：在函数组件中管理简单的本地状态。

&#x20;useEffect

处理副作用，如数据获取、订阅、DOM 操作



```

function DataFetcher() {

  const \[data, setData] = React.

  useState(null);

  

  React.useEffect(() => {

    // 模拟数据获取

    const fetchData = async () => {

      const result = await fetch('/

      api/data').then(res => res.

      json());

      setData(result);

    };

    

    fetchData();

  }, \[]); // 空依赖数组，只在组件挂载时

  执行一次

  

  return <div>{data ? JSON.stringify

  (data) : 'Loading...'}</div>;

}

```

用途 ：处理组件的副作用，如数据获取、订阅管理、DOM 操作等。

&#x20;useContext

订阅 Context，获取当前 Context 值



```

// 创建 Context

const ThemeContext = React.

createContext('light');



// 子组件使用 Context

function ThemedButton() {

  const theme = React.useContext

  (ThemeContext);

  return <button style={{ 

  background: theme }}>Themed 

  Button</button>;

}



// 父组件提供 Context

function App() {

  return (

    <ThemeContext.Provider 

    value="dark">

      <ThemedButton />

    </ThemeContext.Provider>

  );

}

```

用途 ：跨组件层级传递数据，避免 prop drilling。

&#x20;useReducer

复杂状态管理的替代方案，类似 Redux 的 reducer 模式



```

// 定义 reducer

const reducer = (state, action) => {

  switch (action.type) {

    case 'increment':

      return { count: state.count + 

      1 };

    case 'decrement':

      return { count: state.count - 

      1 };

    default:

      return state;

  }

};



function Counter() {

  const \[state, dispatch] = React.

  useReducer(reducer, { count: 0 });

  

  return (

    <div>

      <p>Count: {state.count}</p>

      <button onClick={() => 

      dispatch({ type: 

      'increment' })}>+</button>

      <button onClick={() => 

      dispatch({ type: 

      'decrement' })}>-</button>

    </div>

  );

}

```

用途 ：管理复杂的状态逻辑，包含多个子值或下一个状态依赖于前一个状态。



\### 2. 引用与性能优化 Hooks useRef

创建可变的 ref 对象，用于保存值或 DOM 引用



```

function TextInput() {

  const inputRef = React.useRef

  (null);

  

  const focusInput = () => {

    inputRef.current.focus();

  };

  

  // 也可以用 useRef 保存可变值，不会触

  发重渲染

  const countRef = React.useRef(0);

  

  return (

    <div>

      <input ref={inputRef} 

      type="text" />

      <button onClick={focusInput}>

      聚焦输入框</button>

    </div>

  );

}

```

用途 ：访问 DOM 节点或保存不需要触发重渲染的可变值。

&#x20;useCallback

返回记忆化的回调函数，优化子组件重渲染



```

function Parent() {

  const \[count, setCount] = React.

  useState(0);

  

  // 记忆化的回调函数，只有 count 变化时

  才会重新创建

  const handleClick = React.

  useCallback(() => {

    setCount(count + 1);

  }, \[count]);

  

  return (

    <div>

      <p>Count: {count}</p>

      {/\* 传递给子组件的回调函数是稳定

      的 \*/}

      <Child onClick={handleClick} /

      >

    </div>

  );

}



// 使用 memo 包装的子组件

const Child = React.memo(({ 

onClick }) => {

  console.log('Child 渲染'); // 只有 

  onClick 变化时才会渲染

  return <button onClick={onClick}

  >Click</button>;

});

```

用途 ：避免子组件因回调函数引用变化而不必要地重渲染。

&#x20;useMemo

返回记忆化的值，避免重复计算



```

function ExpensiveComponent({ 

items, filter }) {

  // 只有 items 或 filter 变化时才重新

  计算过滤结果

  const filteredItems = React.

  useMemo(() => {

    console.log('执行昂贵计算...');

    return items.filter(item => 

    item.includes(filter));

  }, \[items, filter]);

  

  return (

    <ul>

      {filteredItems.map(item => (

        <li key={item}>{item}</li>

      ))}

    </ul>

  );

}



function App() {

  const \[items] = React.useState

  (\['apple', 'banana', 'cherry']);

  const \[filter, setFilter] = React.

  useState('');

  const \[other, setOther] = React.

  useState(0); // 不影响 useMemo 的依

  赖

  

  return (

    <div>

      <input 

        value={filter} 

        onChange={e => setFilter(e.

        target.value)} 

        placeholder="Filter..."

      />

      <ExpensiveComponent items=

      {items} filter={filter} />

      <button onClick={() => 

      setOther(o => o + 1)}>

        其他状态更新（不触发昂贵计算）

      </button>

    </div>

  );

}

```

用途 ：缓存昂贵计算的结果，避免在每次渲染时重复计算。



\## 三、并发特性（React 18+）

\### 1. 过渡与优先级管理 useTransition

标记某些更新为"过渡"，可被中断，返回 \[isPending, startTransition]



```

function SearchApp() {

  const \[query, setQuery] = React.

  useState('');

  const \[results, setResults] = 

  React.useState(\[]);

  const \[isPending, 

  startTransition] = React.

  useTransition();

  

  const handleSearch = (e) => {

    const value = e.target.value;

    setQuery(value);

    

    // 将搜索结果更新标记为非紧急过渡

    startTransition(() => {

      const filtered = hugeDataset.

      filter(item => 

        item.includes(value)

      );

      setResults(filtered);

    });

  };

  

  return (

    <div>

      <input value={query} onChange=

      {handleSearch} />

      {/\* 显示加载状态 \*/}

      {isPending \&\& 

      <span>Searching...</span>}

      <ul>

        {results.map(result => (

          <li key={result}>{result}

          </li>

        ))}

      </ul>

    </div>

  );

}

```

用途 ：将某些更新标记为非紧急，让 UI 保持响应，避免阻塞用户交互。

&#x20;startTransition

将更新标记为非紧急过渡，可被更紧急的更新打断



```

function App() {

  const \[tab, setTab] = React.

  useState('home');

  const \[data, setData] = React.

  useState(null);

  

  const switchTab = (newTab) => {

    // 直接更新 tab（紧急更新）

    setTab(newTab);

    

    // 数据加载作为过渡（非紧急）

    React.startTransition(() => {

      const newData = 

      fetchDataForTab(newTab);

      setData(newData);

    });

  };

  

  return (

    <div>

      <nav>

        <button onClick={() => 

        switchTab('home')}>Home</

        button>

        <button onClick={() => 

        switchTab('about')}>About</

        button>

      </nav>

      <div>

        <h2>{tab}</h2>

        {data \&\& <div>{data}</div>}

      </div>

    </div>

  );

}

```

用途 ：将更新标记为低优先级，可被更紧急的更新打断。

&#x20;useDeferredValue

延迟更新某个值，让非紧急更新滞后于紧急更新



```

function SearchResults({ query }) {

  // 延迟 query 的更新，让输入框保持响应

  const deferredQuery = React.

  useDeferredValue(query);

  

  // 基于延迟的值进行过滤

  const filteredResults = React.

  useMemo(() => {

    return hugeDataset.filter(item 

    => 

      item.includes(deferredQuery)

    );

  }, \[deferredQuery]);

  

  // 显示加载状态（当延迟值与实际值不同

  时）

  const isStale = deferredQuery !== 

  query;

  

  return (

    <div>

      {isStale \&\& <span>Updating 

      results...</span>}

      <ul>

        {filteredResults.map(result 

        => (

          <li key={result}>{result}

          </li>

        ))}

      </ul>

    </div>

  );

}



function App() {

  const \[query, setQuery] = React.

  useState('');

  

  return (

    <div>

      <input 

        value={query} 

        onChange={e => setQuery(e.

        target.value)}

        placeholder="Search..."

      />

      <SearchResults query={query} /

      >

    </div>

  );

}

```

用途 ：让某些 UI 更新延迟执行，避免阻塞更紧急的交互。



\### 2. 服务端渲染与状态管理 useId

生成稳定的唯一 ID，用于服务端渲染和客户端 hydration 匹配



```

function FormField({ label, type = 

'text' }) {

  // 生成唯一 ID，在服务端和客户端保持一

  致

  const id = React.useId();

  

  return (

    <div>

      <label htmlFor={id}>{label}</

      label>

      <input id={id} type={type} />

      {/\* 也可以用于 aria 关联 \*/}

      <div aria-describedby={`${id}

      -description`}>

        <input aria-labelledby=

        {id} />

      </div>

      <span id={`${id}-description`}

      >描述信息</span>

    </div>

  );

}



function App() {

  return (

    <form>

      <FormField label="用户名" />

      <FormField label="邮箱" 

      type="email" />

    </form>

  );

}

```

用途 ：解决服务端渲染中使用随机 ID 导致 hydration 不匹配的问题。

&#x20;useSyncExternalStore

订阅外部存储（如 Redux、MobX）的 Hook，避免并发渲染中的撕裂问题



```

// 简单的外部 store 示例

const createStore = (initialState) 

=> {

  let state = initialState;

  const listeners = new Set();

  

  return {

    getState: () => state,

    setState: (newState) => {

      state = newState;

      listeners.forEach(listener => 

      listener());

    },

    subscribe: (listener) => {

      listeners.add(listener);

      return () => listeners.delete

      (listener);

    }

  };

};



const store = createStore({ count: 

0 });



function Counter() {

  // 使用 useSyncExternalStore 订阅外

  部 store

  const state = React.

  useSyncExternalStore(

    store.subscribe,

    store.getState

  );

  

  return (

    <div>

      <p>Count: {state.count}</p>

      <button onClick={() => store.

      setState({ count: state.count 

      + 1 })}>

        增加

      </button>

    </div>

  );

}

```

用途 ：安全地订阅外部状态管理库，避免并发渲染中的状态不一致问题。



\## 四、React 19 新特性

\### 1. 异步数据与 Context use

读取 Promise 或 Context 的值，支持在异步操作和条件语句中使用



```

// 读取 Promise（支持在条件和循环中使

用）

function ProductPage({ productId }) 

{

  if (!productId) {

    return <div>请选择产品</div>;

  }

  

  // 可以在条件语句中使用 use

  const product = React.use

  (fetchProduct(productId));

  

  return (

    <div>

      <h1>{product.name}</h1>

      <p>{product.description}</p>

    </div>

  );

}



// 读取 Context（更灵活）

function ThemedComponent() {

  // 也可以在条件语句中使用

  const isDark = true;

  if (isDark) {

    const theme = React.use

    (DarkTheme);

    return <div style={{ 

    background: theme.background }}

    >Dark Mode</div>;

  }

  

  const theme = React.use

  (LightTheme);

  return <div style={{ background: 

  theme.background }}>Light Mode</

  div>;

}

```

用途 ：更灵活地读取 Promise 和 Context，支持在条件语句和循环中使用。



\### 2. 乐观更新与表单状态 useOptimistic

乐观更新 Hook，在异步操作完成前显示预期结果



```

// 定义 reducer

const reducer = (state, action) => {

  switch (action.type) {

    case 'add':

      return \[...state, action.

      payload];

    default:

      return state;

  }

};



function TodoList() {

  const \[todos, setTodos] = React.

  useState(\[]);

  // 乐观更新状态

  const \[optimisticTodos, 

  addOptimistic] = React.

  useOptimistic(

    todos,

    reducer

  );

  

  const addTodo = async (text) => {

    const newTodo = { id: Date.now

    (), text, completed: false };

    

    // 立即显示乐观更新（无需等待服务器响

    应）

    addOptimistic({ type: 'add', 

    payload: newTodo });

    

    try {

      // 模拟 API 调用

      await new Promise(resolve => 

      setTimeout(resolve, 1000));

      // 实际添加到真实状态

      setTodos(prev => \[...prev, 

      newTodo]);

    } catch (error) {

      // 如果失败，乐观更新会自动回滚

      console.error('添加失败:', 

      error);

    }

  };

  

  return (

    <div>

      <button onClick={() => addTodo

      ('New Todo')}>

        添加待办（乐观更新）

      </button>

      <ul>

        {/\* 显示乐观状态 \*/}

        {optimisticTodos.map(todo 

        => (

          <li key={todo.id}>{todo.

          text}</li>

        ))}

      </ul>

    </div>

  );

}

```

用途 ：提升用户体验，在异步操作完成前立即显示预期结果。

&#x20;useActionState

管理表单提交状态的 Hook，获取上一次提交的结果



```

// 表单 action 函数

async function submitForm

(prevState, formData) {

  const name = formData.get('name');

  const email = formData.get

  ('email');

  

  // 模拟表单提交

  try {

    await new Promise(resolve => 

    setTimeout(resolve, 1000));

    return { 

      success: true, 

      message: `提交成功！欢迎 ${name}

      ` 

    };

  } catch (error) {

    return { 

      success: false, 

      message: '提交失败，请重试' 

    };

  }

}



function ContactForm() {

  // useActionState(action, 

  initialState)

  const \[state, formAction, 

  isPending] = React.useActionState(

    submitForm,

    { success: null, message: '' }

  );

  

  return (

    <form action={formAction}>

      <div>

        <label>姓名：</label>

        <input type="text" 

        name="name" required />

      </div>

      <div>

        <label>邮箱：</label>

        <input type="email" 

        name="email" required />

      </div>

      <button type="submit" 

      disabled={isPending}>

        {isPending ? '提交中...' : '

        提交'}

      </button>

      

      {/\* 显示上一次提交的结果 \*/}

      {state.success !== null \&\& (

        <div style={{ color: state.

        success ? 'green' : 'red' }}

        >

          {state.message}

        </div>

      )}

    </form>

  );

}

```

用途 ：管理表单提交状态，简化 Server Actions 的状态管理。



\## 五、API 版本对照总览

分类 API 引入版本 主要用途 基础组件 Component React 0.13 类组件基类 PureComponent React 15.3 浅比较优化的类组件 Fragment React 16.2 空包裹组件 Suspense React 16.6 异步加载占位 元素操作 createElement React 0.13 创建 React 元素 cloneElement React 0.13 克隆并修改元素 引用转发 createRef React 16.3 创建 ref 对象 forwardRef React 16.3 转发 ref 到子组件 性能优化 lazy React 16.6 懒加载组件 memo React 16.6 记忆化组件 基础 Hooks useState React 16.8 函数组件状态 useEffect React 16.8 副作用处理 useContext React 16.8 订阅 Context useReducer React 16.8 复杂状态管理 引用 Hooks useRef React 16.8 DOM 引用或可变值 优化 Hooks useCallback React 16.8 记忆化回调 useMemo React 16.8 记忆化计算值 并发特性 useTransition React 18 过渡状态管理 startTransition React 18 标记过渡更新 useDeferredValue React 18 延迟值更新 useId React 18 唯一 ID 生成 useSyncExternalStore React 18 外部存储订阅 React 19 新特性 use React 19 灵活读取 Promise/Context useOptimistic React 19 乐观更新 useActionState React 19 表单状态管理 useEffectEvent React 19 Effect 事件 cache React 19 函数缓存



\## 六、最佳实践建议

\### 1. 基础组件使用

\- 优先使用函数组件 ：Hooks 提供了更简洁的状态管理方式，类组件主要用于维护遗留代码。

\- 合理使用 memo ：只在性能问题明确时使用 React.memo ，过度使用反而可能降低性能。

\- lazy + Suspense 组合 ：用于路由级别的代码分割，显著减少初始加载时间。

\### 2. Hooks 使用规范

\- 遵循 Hooks 规则 ：只在函数组件顶层调用 Hooks，不要在循环、条件或嵌套函数中调用（React 19 的 use Hook 例外）。

\- 依赖数组管理 ：正确设置 useEffect 、 useCallback 、 useMemo 的依赖数组，避免遗漏或冗余依赖。

\- useRef 场景 ：使用 useRef 保存不需要触发重渲染的值，如定时器 ID、DOM 引用等。

\### 3. 并发特性应用

\- 识别紧急与非紧急更新 ：用户交互（如输入、点击）是紧急更新，搜索过滤、数据加载是非紧急更新。

\- useTransition vs useDeferredValue ：

&#x20; - useTransition ：让你控制何时开始过渡（主动调用 startTransition ）

&#x20; - useDeferredValue ：让你延迟某个值的更新（被动延迟）

\- useSyncExternalStore ：如果你使用外部状态管理库（如 Redux），确保使用此 Hook 避免并发渲染问题。

\### 4. React 19 新特性

\- use Hook ：替代 useContext 和 Suspense 模式，提供更灵活的异步数据获取方式。

\- useOptimistic ：在表单提交、数据更新等场景使用，显著提升用户体验。

\- useActionState ：配合 Server Actions 使用，简化表单状态管理。

\## 七、注意事项

1\. 版本兼容性 ：

&#x20;  

&#x20;  - 本文档基于 React 19.3.0 版本

&#x20;  - React 18 的并发特性需要 React 18+ 和支持并发的渲染器（如 React DOM 18）

&#x20;  - React 19 的新特性需要 React 19+ 版本

2\. 不稳定 API ：

&#x20;  

&#x20;  - 以 unstable\_ 为前缀的 API 可能在未来版本中发生重大变更

&#x20;  - 不建议在生产环境中使用不稳定 API

3\. 内部导出 ：

&#x20;  

&#x20;  - \_\_CLIENT\_INTERNALS\_DO\_NOT\_USE\_OR\_WARN\_USERS\_THEY\_CANNOT\_UPGRADE 是 React 内部使用的

&#x20;  - 应用开发者不应直接使用这些内部 API

4\. 并发模式 ：

&#x20;  

&#x20;  - React 18+ 的并发特性需要启用并发模式才能完全生效

&#x20;  - 在传统模式下，部分 API 行为会有所不同

5\. 服务端渲染 ：

&#x20;  

&#x20;  - useId 专为 SSR 场景设计，解决 hydration 不匹配问题

&#x20;  - 服务端组件和客户端组件的 API 使用有所不同

\## 附录：完整 API 索引

\### 按字母顺序排列

\- Activity - React 19，并发追踪标记组件

\- addTransitionType - React 19，添加过渡类型

\- cache - React 19，函数缓存

\- cacheSignal - React 19，缓存信号

\- Children - 子元素处理工具集

\- cloneElement - 克隆 React 元素

\- Component - 类组件基类

\- createContext - 创建 Context

\- createElement - 创建 React 元素

\- createRef - 创建 ref 对象

\- forwardRef - 转发 ref

\- Fragment - 空包裹组件

\- isValidElement - 验证 React 元素

\- lazy - 懒加载组件

\- memo - 记忆化组件

\- Profiler - 性能分析组件

\- PureComponent - 纯组件基类

\- startTransition - 标记过渡更新

\- StrictMode - 严格模式组件

\- Suspense - 异步加载占位组件

\- use - React 19，读取 Promise/Context

\- useActionState - React 19，表单状态管理

\- useCallback - 记忆化回调函数

\- useContext - 订阅 Context

\- useDeferredValue - React 18，延迟值更新

\- useEffect - 副作用处理

\- useEffectEvent - React 19，Effect 事件

\- useId - React 18，生成唯一 ID

\- useImperativeHandle - 自定义 ref 暴露值

\- useInsertionEffect - React 18，CSS-in-JS 样式注入

\- useLayoutEffect - 同步执行的副作用

\- useMemo - 记忆化计算值

\- useOptimistic - React 19，乐观更新

\- useReducer - 复杂状态管理

\- useRef - DOM 引用或可变值

\- useState - 函数组件状态

\- useSyncExternalStore - React 18，外部存储订阅

\- useTransition - React 18，过渡状态管理

\- version - React 版本号

\- ViewTransition - React 19，视图过渡组件

\### 按版本分类

React 0.13+ ：



\- Component, createElement, cloneElement, isValidElement, Children

React 15.3+ ：



\- PureComponent

React 16.2+ ：



\- Fragment

React 16.3+ ：



\- createContext, createRef, forwardRef, StrictMode

React 16.5+ ：



\- Profiler

React 16.6+ ：



\- Suspense, lazy, memo

React 16.8+ （Hooks）：



\- useState, useEffect, useContext, useReducer, useCallback, useMemo, useRef, useImperativeHandle, useLayoutEffect, useDebugValue

React 18+ ：



\- useTransition, startTransition, useDeferredValue, useId, useSyncExternalStore, useInsertionEffect

React 19+ ：



\- use, useOptimistic, useActionState, useEffectEvent, cache, cacheSignal, ViewTransition, Activity, addTransitionType


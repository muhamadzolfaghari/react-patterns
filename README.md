# React Patterns

## 1. Container-Presenter

The idea is to split the logic and the UI. The container is a smart component that handles the business logic, such as fetching data and managing local state, while the presenter is a dumb or simple component that only renders and displays data.

```tsx
const UserContainer = () => {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    fetch("/api/users")
      .then((res) => res.json())
      .then(setUsers);
  }, []);

  return <UserList users={users} />;
};

const UserList = ({ users }) => (
  <ul>
    {users.map((u) => (
      <li key={u.id}>{u.name}</li>
    ))}
  </ul>
);
```

## 2. Compound Component

A way to make multiple small components work together through a centralized context.

```tsx
const TabsContext = createContext();

const Tabs = ({ children }) => {
  const [active, setActive] = useState(0);

  return (
    <TabsContext.Provider value={{ active, setActive }}>
      {children}
    </TabsContext.Provider>
  );
};

Tabs.Tab = ({ index, children }) => {
  const { active, setActive } = useContext(TabsContext);

  return (
    <button
      style={{ color: active === index ? "currentColor" : "blue" }}
      onClick={() => setActive(index)}
    >
      {children}
    </button>
  );
};

Tabs.Panel = ({ index, children }) => {
  const { active } = useContext(TabsContext);

  if (index !== active) return null;

  return <main>{children}</main>;
};

// Example of usage
const App = () => (
  <Tabs>
    <Tabs.Tab index={0}>Home</Tabs.Tab>
    <Tabs.Tab index={1}>Profile</Tabs.Tab>
    <Tabs.Panel index={0}>This is the Home panel</Tabs.Panel>
    <Tabs.Panel index={1}>This is the Profile panel</Tabs.Panel>
  </Tabs>
);
```

## 3. Custom Hooks

Custom hooks help separate business logic from UI components, improving reusability, maintainability, and DRY compliance.

```tsx
const useOnline = () => {
  const [online, setOnline] = useState(navigator.onLine);

  useEffect(() => {
    const handleOnline = () => setOnline(true);
    const handleOffline = () => setOnline(false);

    window.addEventListener("online", handleOnline);
    window.addEventListener("offline", handleOffline);

    return () => {
      window.removeEventListener("online", handleOnline);
      window.removeEventListener("offline", handleOffline);
    };
  }, []);

  return online;
};

// Usage
const Status = () => {
  const online = useOnline();
  return <p>You are {online ? "Online" : "Offline"}</p>;
};
```

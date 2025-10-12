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

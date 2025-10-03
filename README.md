### Run second worker
```
cd worker2 && npx wrangler dev
```

### Run first worker
```
cd worker1 && npx wrangler dev
```

### Open http://localhost:62034 (1st worker port, may be different)

Result:
```
{}
```

Expected:
```
{
  "var1": "value1",
  "var2": "value2"
}
```

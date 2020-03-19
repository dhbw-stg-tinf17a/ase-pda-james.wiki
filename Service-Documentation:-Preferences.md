# General
The Preferences Service allows other services and usecases to store and retrieve persistent key value data.
# Usage
## Retrieve a value
```
preferences.get("ms_todo_token").then((value)=>{
    console.log(value);
});
```

## Store a value
```
preferences.set("chat_id_ms_todo", ctx.chat.id).then(()=>{
    console.log("chat_id_ms_todo has been set");
});
```
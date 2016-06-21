#### User
```
{
    email: {
        type: String,
        required: true,
        unique: true
    },
    password: {
        type: String,
        required: true
    },
    created_at: Date,
    updated_at: Date,
    admin: { type: Boolean, default: false },
    roles: #Array of type role, create new roleSchema
}
```  

#### Resume Profile
```
{ 
    email: {
        type: String,
        required: true
    },
    name: {
        type: String, 
        required: true 
    },
    resume: { type: Resume },
    edited: { type: Resume },
    created_at: Date,
    updated_at: Date
}
```

#### Resume
```
{ 
    email: {
        type: String,
        required: true
    },
    resume: String,
    ver: Number,
    created_at: Date,
    updated_at: Date
}
```

#### Message  
```
{ 
    name: {
        type: String,
        required: true
    },
    email: {
        type: String,
        required: true
    },
    message: {
        type: String,
        required: true
    },
    created_at: Date
}
```

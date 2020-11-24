## Schema

**User**

```javascript
{
    name: {
        type: String,
        trim: true,
    },
    email: {
        type: String,
        trim: true,
    },
    imageURL: {
        type: String,
        trim: true,
    },
    oauthId: {
        type: String,
        trim: true,
    },
    status: {
        type: Boolean,
    },
    projects: [
       {
            type: mongoose.Schema.Types.ObjectId,
            ref: 'Projects',
       },
    ],
    recentProject: {
        type: mongoose.Schema.Types.ObjectId,
        ref: 'Projects',
    }
}
```

**Project**

```javascript
{
    title: {
        type: String,
        required: true, 
        trim: true, 
    },
    description: {
        type: String,
    },
    type: {
        type: String,
    },
    dsn: {
        type: String,
    },
    owner: {
            type: mongoose.Schema.Types.ObjectId, 
            ref: "User",
    },
    members: [
        {
            type: mongoose.Schema.Types.ObjectId, 
            ref: "User",
        }
    ],
    issues: [
        {
            type: mongoose.Schema.Types.ObjectId, 
            ref: "Issue",
        }
    ],
    {
        timestamps: true
    }
}
```

**Issue**

```javascript
// 매우 많이 수정 될 예정

{
    title: {
        type: String,
        required: true, 
        trim: true, 
    },
    description: {
        type: String,
    },
    comments: [
        commentSchema
    ],
    {
        timestamps: true
    }
}
```

**Comment**

```javascript
{
    description: {
        type: String,
        required: true,  
    }, 
    writer: {
      	type: mongoose.Schema.Types.ObjectId, 
        ref: "User",
    },
    {
        timestamps: true
    }
}
```


Format
```
{
    "nodes": {
        "id": string,
        "isMain"?: string,
    }[],
    "links": {
        "source": string,
        "target": string
    }[],
    "info": {
        "id": string,
        "onyomi": string[],
        "kunyomi": string[],
        "meaning": string[]
    }
}
```

Example
```
{
    "nodes": [ 
        { 
            "id": "山",
            "isMain": "true"
        },
        {
            "id": "登"
        }
    ],
    "links": [
        {
            "source": "登",
            "target": "山"
        }
    ],
    "info": {
        "id": "山",
        "onyomi": ["サン", "セン"],
        "kunyomi": ["ヤマ"],
        "meaning": ["mountain"]
    }
}
```
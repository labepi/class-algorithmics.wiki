# Introduction

# Lists

```c
typedef struct list_node
{
    int info;
    struct list_node *next;
} list_node_type;
```


```c
typedef struct list_node
{
    struct list_node *prev;
    int info;
    struct list_node *next;
} list_node_type;
```

# Binary Trees

```c
typedef struct tree_node
{
    int info;
    struct tree_node *lchild;
    struct tree_node *rchild;
} tree_node_type;
```

# Balanced Trees

```c
typedef struct tree_node
{
    struct tree_node *parent;
    int info;
    unsigned int height;
    struct tree_node *lchild;
    struct tree_node *rchild;
} tree_node_type;
```

# Hash Tables
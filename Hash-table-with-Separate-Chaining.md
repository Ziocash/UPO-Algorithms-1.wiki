# Hash table with Separate Chaining (Standard)

Hash table is a standard data structure, widely used in many abstract data structures (ADSs) implementations which associate content with an address, obtained by an hash function. Many ADSs use hashmap implementation, like `Map` and `Set` in Java.

The separate chaining is a technique to handle collisions:

1. hashing content
2. storing content in hash address using a collision list (unordered linked list)

![separate chaining - provided by Wikipedia](https://upload.wikimedia.org/wikipedia/commons/thumb/d/d0/Hash_table_5_0_1_1_1_1_1_LL.svg/1920px-Hash_table_5_0_1_1_1_1_1_LL.svg.png)

**Hash table with separate chaining (standard) is in the same file with the one using linear probing.**

## Implementation

In this repository, the API function signature states:

Public header:

```c
//Hash table with separate chaining type definition
typedef struct upo_ht_sepchain_s *upo_ht_sepchain_t;

//Pointer to hashing function
typedef size_t (*upo_ht_hasher_t)(const void *, size_t);

//Pointer to comparator
typedef int (*upo_ht_comparator_t)(const void *, const void *);

//Pointer to visit function
typedef void (*upo_ht_visitor_t)(void *, void *, void *);

//Example of hash function
size_t upo_ht_hash_int_div(const void *x, size_t m)
{
    /* preconditions */
    assert(x != NULL);
    assert(m > 0);

    return *((int *)x) % m;
}
```

Private header:

```c
//Hash table list node structure
struct upo_ht_sepchain_list_node_s
{
    void *key;
    void *value;
    struct upo_ht_sepchain_list_node_s *next;
};

//List node type definition 
typedef struct upo_ht_sepchain_list_node_s upo_ht_sepchain_list_node_t;

//Hash table slot structure
struct upo_ht_sepchain_slot_s
{
    upo_ht_sepchain_list_node_t *head;
};

//Slot type definition
typedef struct upo_ht_sepchain_slot_s upo_ht_sepchain_slot_t;

//Hash table structure
struct upo_ht_sepchain_s
{
    upo_ht_sepchain_slot_t *slots;
    size_t capacity;
    size_t size;
    upo_ht_hasher_t key_hash;
    upo_ht_comparator_t key_cmp;
};
```

## Supported operations

The requirements are met when all declared functions in `hashtable.h` file are correctly implemented.

### Create hash table

Creates a brand new hash table, with the given key comparison function and the given hash function, with `m` slots.

```c
upo_ht_sepchain_t upo_ht_sepchain_create(size_t m, upo_ht_hasher_t key_hash, upo_ht_comparator_t key_cmp);
```

Can be implemented with a simple `malloc` function sizing memory around `struct upo_ht_sepchain_s`, then allocating space for `m` slots with `upo_ht_sepchain_slot_t` for each slot.

It's important to initialize correctly `head` for each slot. `capacity`, `size`, `key_hash` and `key_cmp` must be initialized to properly initialize the whole hash table.

```c
upo_ht_sepchain_t upo_ht_sepchain_create(size_t m, upo_ht_hasher_t key_hash, upo_ht_comparator_t key_cmp)
{
    upo_ht_sepchain_t ht = NULL;
    size_t i = 0;

    /* preconditions */
    assert(key_hash != NULL);
    assert(key_cmp != NULL);

    /* Allocate memory for the hash table type */
    ht = malloc(sizeof(struct upo_ht_sepchain_s));
    if (ht == NULL)
    {
        perror("Unable to allocate memory for Hash Table with Separate Chaining");
        abort();
    }

    if (m > 0)
    {
        /* Allocate memory for the array of slots */
        ht->slots = malloc(m * sizeof(upo_ht_sepchain_slot_t));
        if (ht->slots == NULL)
        {
            perror("Unable to allocate memory for slots of the Hash Table with Separate Chaining");
            abort();
        }

        /* Initialize slots */
        for (i = 0; i < m; ++i)
        {
            ht->slots[i].head = NULL;
        }
    }
    else
    {
        ht->slots = NULL;
    }

    /* Initialize the other fields */
    ht->capacity = m;
    ht->size = 0;
    ht->key_hash = key_hash;
    ht->key_cmp = key_cmp;

    return ht;
}
```

**IMPORTANT**:
It's important to set all the pointers to `NULL`.

Not setting the pointers to `NULL` leads to warnings and unexpected behavior.

Not setting `ht->key_cmp` and `ht->key_hash` leads to errors because are used to .

### Destroy table

Destroys the given hash table.

```c
void upo_ht_sepchain_destroy(upo_ht_sepchain_t ht, int destroy_data);
```

Can be implemented as a clear function, then freeing slots and hash table pointers.

**IMPORTANT**: Requires clear function.

```c
void upo_ht_sepchain_destroy(upo_ht_sepchain_t ht, int destroy_data)
{
    if (ht != NULL)
    {
        upo_ht_sepchain_clear(ht, destroy_data);
        free(ht->slots);
        free(ht);
    }
}
```

### Clear table

Clears the hash table, deleting user-given data if `destroy_data` is flagged.

```c
void upo_ht_sepchain_clear(upo_ht_sepchain_t ht, int destroy_data);
```

Can be implemented with a iterative function, checking if current indexed slot has a `head` pointer list, deleting the pointed linked and deleting user-given data if `destroy_data` is flagged.
  
```c
void upo_ht_sepchain_clear(upo_ht_sepchain_t ht, int destroy_data)
{
    if (ht != NULL && ht->slots != NULL)
    {
        size_t i = 0;

        /* For each slot, clear the associated list of collisions */
        for (i = 0; i < ht->capacity; ++i)
        {
            upo_ht_sepchain_list_node_t *list = NULL;

            list = ht->slots[i].head;
            while (list != NULL)
            {
                upo_ht_sepchain_list_node_t *node = list;

                list = list->next;

                if (destroy_data)
                {
                    free(node->key);
                    free(node->value);
                }

                free(node);
            }
            ht->slots[i].head = NULL;
        }
        ht->size = 0;
    }
}
```

It's important to initialize `head` to `NULL` to avoid warnings or unexpected behavior when checking if a list is linked.

### Put node into table

Adds an element to the given hash table (respecting hash table structure and collision avoidance technique), inserting on hash address if available.

If given hash cell is free, assigns the given key and value in the linked list, otherwise, changes the value in the linked list node returning the old value.

```c
void *upo_ht_sepchain_put(upo_ht_sepchain_t ht, void *key, void *value);
```

This function is made by two sections:

- Section 1:
  - the current slot is full but keys are different.
- Section 2:
  - if the key of the current slot is `NULL`, allocates a list node to store the given `key` and the given `value`.
  - otherwise reads the stored value in stores it in `old_value` and replaces it with the given new one.
  
```c
void *upo_ht_sepchain_put(upo_ht_sepchain_t ht, void *key, void *value)
{
    if (ht == NULL)
        return NULL;

    void *old_value = NULL;

    upo_ht_hasher_t hasher = ht->key_hash;
    size_t hash = hasher(key, ht->capacity);
    upo_ht_sepchain_list_node_t *node = ht->slots[hash].head;
    upo_ht_comparator_t cmp = ht->key_cmp;

    while (node != NULL && cmp(key, node->key) != 0)
        node = node->next;
    if (node == NULL) //Insert new key value pair
    {
        node = malloc(sizeof(upo_ht_sepchain_list_node_t));
        node->key = key;
        node->value = value;
        node->next = ht->slots[hash].head;
        ht->slots[hash].head = node;
    }
    else //Replace value
    {
        old_value = node->value;
        node->value = value;
    }

    return old_value;
}
```

### Insert node into table

Adds an element to the given hash table (respecting hash table structure and collision avoidance technique), inserting on hash address if available.

If given hash cell is free, assigns the given key and value in the linked list, otherwise, no changers are made.

```c
void upo_ht_sepchain_insert(upo_ht_sepchain_t ht, void *key, void *value);
```

This function is made by two sections:

- Section 1:
  - the current slot is full but keys are different.
- Section 2:
  - if the key of the current slot is `NULL`, allocates a list node to store the given `key` and the given `value`.

```c
void upo_ht_sepchain_insert(upo_ht_sepchain_t ht, void *key, void *value)
{
    if (ht == NULL)
        return;

    upo_ht_hasher_t hasher = ht->key_hash;
    size_t hash = hasher(key, ht->capacity);
    upo_ht_sepchain_list_node_t *node = ht->slots[hash].head;
    upo_ht_comparator_t cmp = ht->key_cmp;

    while (node != NULL && cmp(key, node->key) != 0)
        node = node->next;
    if (node == NULL)
    {
        node = malloc(sizeof(upo_ht_sepchain_list_node_t));
        node->key = key;
        node->value = value;
        node->next = ht->slots[hash].head;
        ht->slots[hash].head = node;
    }
}
```

### Get a value by key

Returns the value of the given key in the given hash table.

```c
void *upo_ht_sepchain_get(const upo_ht_sepchain_t ht, const void *key);
```

Very similar to the insert one (structure), this function hashes the key and searches in the connected linked list the given key, returning value if the node exists otherwise `NULL`.

```c
void *upo_ht_sepchain_get(const upo_ht_sepchain_t ht, const void *key)
{
    if (ht == NULL)
        return NULL;

    upo_ht_hasher_t hasher = ht->key_hash;
    size_t hash = hasher(key, ht->capacity);
    upo_ht_sepchain_list_node_t *node = ht->slots[hash].head;
    upo_ht_comparator_t cmp = ht->key_cmp;

    while (node != NULL && cmp(key, node->key) != 0)
        node = node->next;
    if (node != NULL)
        return node->value;
    else
        return NULL;
}
```

### Contains

Returns if the given hash table contains the given key.

```c
int upo_ht_sepchain_contains(const upo_ht_sepchain_t ht, const void *key);
```

Literally the same implementation of the get function, but returning 1 if the given key is found, otherwise 0.

```c
int upo_ht_sepchain_contains(const upo_ht_sepchain_t ht, const void *key)
{
    if (ht == NULL)
        return 0;

    upo_ht_hasher_t hasher = ht->key_hash;
    size_t hash = hasher(key, ht->capacity);
    upo_ht_sepchain_list_node_t *node = ht->slots[hash].head;
    upo_ht_comparator_t cmp = ht->key_cmp;

    while (node != NULL && cmp(key, node->key) != 0)
        node = node->next;
    if (node != NULL)
        return 1;
    else
        return 0;
}
```

### Delete value

Deletes the given key in the given hash table, deleting user-given data if `destroy_data` is flagged.

```c
void upo_ht_sepchain_delete(upo_ht_sepchain_t ht, const void *key, int destroy_data);
```

Like the contains function, searches for an hash which is equal to the given key.

The difference is in the linked list handling, which has 2 possible cases:

- current node is head of the list.
- current node is in the middle of the list.

Both are solved maintaining the previous node in a temporary variable, then checking if this value is `NULL` or not:

- if is `NULL` use `head` to point at `node->next`.
- if is not `NULL` use `ptr` to set `ptr->next` to `node->next`.

```c
void upo_ht_sepchain_delete(upo_ht_sepchain_t ht, const void *key, int destroy_data)
{
    if (ht == NULL)
        return;

    upo_ht_hasher_t hasher = ht->key_hash;
    size_t hash = hasher(key, ht->capacity);
    upo_ht_sepchain_list_node_t *node = ht->slots[hash].head;
    upo_ht_sepchain_list_node_t *ptr = NULL;
    upo_ht_comparator_t cmp = ht->key_cmp;

    //Search in the linked list for the given key
    while (node != NULL && cmp(key, node->key) != 0)
    {
        //ptr is the previous node
        ptr = node;
        node = node->next;
    }
    if (node != NULL)
    {
        //Handling list node deletion when having a previous node or not
        if (ptr == NULL)
            ht->slots[hash].head = node->next;
        else
            ptr->next = node->next;
    }
    if (destroy_data)
    {
        free(node->key);
        free(node->value);
    }
    free(node);
}
```

### Hash table size

Returns the number of nodes stored in the given hash table.

```c
size_t upo_ht_sepchain_size(const upo_ht_sepchain_t ht);
```

Implemented as an iterative check on every `head` not equal to `NULL`, counting linked elements.
  
```c
size_t upo_ht_sepchain_size(const upo_ht_sepchain_t ht)
{
    if (ht == NULL)
        return 0;
    size_t size = 0;
    for (size_t i = 0; i < ht->capacity; i++)
    {
        upo_ht_sepchain_list_node_t *node = ht->slots[i].head;
        while (node != NULL)
        {
            if (node->key != NULL)
                size++;
            node = node->next;
        }
    }
    return size;
}
```

### Is hash table empty?

Tells if the given hash table is empty.

```c
int upo_ht_sepchain_is_empty(const upo_ht_sepchain_t ht);
```

**IMPORTANT**: requires size function to work properly.

Conditional return based on hash table size, if is not empty return 0, otherwise 1.
  
```c
int upo_ht_sepchain_is_empty(const upo_ht_sepchain_t ht)
{
    return upo_ht_sepchain_size(ht) == 0 ? 1 : 0;
}
```

### Hash table capacity

Returns how many keys can be stored in the given table.

```c
size_t upo_ht_sepchain_capacity(const upo_ht_sepchain_t ht);
```

Implemented as a simple conditional return, returning capacity it `ht` is not `NULL`, otherwise 0.

```c
size_t upo_ht_sepchain_capacity(const upo_ht_sepchain_t ht)
{
    return (ht != NULL) ? ht->capacity : 0;
}
```

### Hash table load factor

Returns the occupation ratio dividing size with capacity.

```c
double upo_ht_sepchain_load_factor(const upo_ht_sepchain_t ht);
```

Returns the result given by size divided by capacity.

```c
double upo_ht_sepchain_load_factor(const upo_ht_sepchain_t ht)
{
    return upo_ht_sepchain_size(ht) / (double)upo_ht_sepchain_capacity(ht);
}
```

## Advanced operations

### Build key list

A private function that allows to build a key list appending the given key to the given list.

```c
//It's FUNDAMENTAL to pass the address of the list instead of the list itself
void upo_ht_build_key_list(void *key, upo_ht_key_list_t *list)
{
    upo_ht_key_list_node_t *list_node = malloc(sizeof(upo_ht_key_list_node_t));
    list_node->next = NULL;
    upo_ht_key_list_node_t *ptr_node = (*list);
    list_node->key = key;
    if (*list == NULL)
        *list = list_node;
    else
    {
        while (ptr_node->next != NULL)
            ptr_node = ptr_node->next;
        ptr_node->next = list_node;
    }
}
```

### Keys

Returns the keys in the given hash table.

```c
upo_ht_key_list_t upo_ht_sepchain_keys(const upo_ht_sepchain_t ht);
```

Using the hash table structure, you need to iterate on the whole hash table and each linked list to find the keys.

Implemented as a simple iteration for the whole capacity and for each slot iterate on the connected list, adding a node with `upo_ht_build_key_list` function to the key list.

**IMPORTANT**: requires `upo_ht_build_key_list` function.

```c
upo_ht_key_list_t upo_ht_sepchain_keys(const upo_ht_sepchain_t ht)
{
    if (ht == NULL)
        return NULL;
    upo_ht_key_list_t list = NULL;
    for (size_t i = 0; i < ht->capacity; i++)
    {
        upo_ht_sepchain_list_node_t *node = ht->slots[i].head;
        while (node != NULL)
        {
            if (node->key != NULL)
                upo_ht_build_key_list(node->key, &list);
            node = node->next;
        }
    }
    return list;
}
```

### Traverse hash table

Traverses in the given hash table.

Performs an acton with the given `visitor` and `visit_context`.

```c
void upo_ht_sepchain_traverse(const upo_ht_sepchain_t ht, upo_ht_visitor_t visit, void *visit_context);
```

For each node containing a key, the function performs a visit with the given visitor function

```c
void upo_ht_sepchain_traverse(const upo_ht_sepchain_t ht, upo_ht_visitor_t visit, void *visit_context)
{
    for (size_t i = 0; i < ht->capacity; i++)
    {
        upo_ht_sepchain_list_node_t *node = ht->slots[i].head;
        while (node != NULL)
        {
            visit(node->key, node->value, visit_context);
            node = node->next;
        }
    }
}
```

## Available functions complexities

### Basic operations

Function | Worst case complexity
---------|---------
 Create | linear in the capacity `m` of the hash table, `O(m)`
 Destroy | linear in the capacity `m` of the hash table, `O(m)`
 Clear | linear in the capacity `m` of the hash table, `O(m)`
 Put | linear in the number `n` of elements, `O(n)`
 Insert | linear in the number `n` of elements, `O(n)`
 Get | linear in the number `n` of elements, `O(n)`
 Contains | linear in the number `n` of elements, `O(n)`
 Delete | linear in the number `n` of elements, `O(n)`
 Size | linear in the capacity `m` of the hash table, `O(m)`
 Capacity | constant, `O(1)`
 Load factor | constant, `O(1)`
 IsEmpty | constant, `O(1)`

### Extra operations

Function | Worst case complexity
---------|---------
Keys | linear in the number `m` of slots, `O(m)`
Traverse | linear in the number `m` of slots, `O(m)`

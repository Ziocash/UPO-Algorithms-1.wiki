# Hash table with Linear Probing (or Open Addressing)

Hash table is a standard data structure, widely used in many abstract data structures (ADSs) implementations which associate content with an address, obtained by an hash function. Many ADSs use hashmap implementation, like `Map` and `Set` in Java.

The linear probing is a technique to handle collisions:

1. hashing content
2. storing content in hash address
   1. if the address is free (either can be empty or containing deleted content) it stores the value
   2. if the address is in use, the address hops to the next one

![linear probing - provided by Wikipedia](https://upload.wikimedia.org/wikipedia/commons/thumb/b/bf/Hash_table_5_0_1_1_1_1_0_SP.svg/1024px-Hash_table_5_0_1_1_1_1_0_SP.svg.png)

**Hash table with linear probing is in the same file with the one using separate chaining.**

## Implementation

In this repository, the API function signature states:

Public header:

```c
//hashtable with linear probing type definition
typedef struct upo_ht_linprob_s *upo_ht_linprob_t;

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
//Hash table slot structure
struct upo_ht_linprob_slot_s
{
    void *key;
    void *value;
    int tombstone;
};

//Slot type definition 
typedef struct upo_ht_linprob_slot_s upo_ht_linprob_slot_t;

//Hash table structure
struct upo_ht_linprob_s
{
    upo_ht_linprob_slot_t *slots;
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
upo_ht_linprob_t upo_ht_linprob_create(size_t m, upo_ht_hasher_t hasher, upo_ht_comparator_t key_cmp);
```

Can be implemented with a simple `malloc` function sizing memory around `struct upo_ht_linprob_s`, then allocating space for `m` slots with `upo_ht_linprob_slot_t` for each slot.

It's important to initialize correctly `key` `value` and `tombstone` for each slot. `capacity`, `size`, `key_hash` and `key_cmp` must be initialized to properly initialize the whole hash table.

```c
upo_ht_linprob_t upo_ht_linprob_create(size_t m, upo_ht_hasher_t key_hash, upo_ht_comparator_t key_cmp)
{
    upo_ht_linprob_t ht = NULL;
    size_t i = 0;

    /* preconditions */
    assert(key_hash != NULL);
    assert(key_cmp != NULL);

    /* Allocate memory for the hash table type */
    ht = malloc(sizeof(struct upo_ht_linprob_s));
    if (ht == NULL)
    {
        perror("Unable to allocate memory for Hash Table with Linear Probing");
        abort();
    }

    /* Allocate memory for the array of slots */
    if (m > 0)
    {
        ht->slots = malloc(m * sizeof(upo_ht_linprob_slot_t));
        if (ht->slots == NULL)
        {
            perror("Unable to allocate memory for slots of the Hash Table with Separate Chaining");
            abort();
        }

        /* Initialize the slots */
        for (i = 0; i < m; ++i)
        {
            ht->slots[i].key = NULL;
            ht->slots[i].value = NULL;
            ht->slots[i].tombstone = 0;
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
void upo_ht_linprob_destroy(upo_ht_linprob_t ht, int destroy_data);
```

Can be implemented as a clear function, then freeing slots and hash table pointers.

**IMPORTANT**: Requires clear function.

```c
void upo_ht_linprob_destroy(upo_ht_linprob_t ht, int destroy_data)
{
    if (ht != NULL)
    {
        upo_ht_linprob_clear(ht, destroy_data);
        free(ht->slots);
        free(ht);
    }
}
```

### Clear table

Clears the hash table, deleting user-given data if `destroy_data` is flagged.

```c
void upo_ht_linprob_clear(upo_ht_linprob_t ht, int destroy_data);
```

Can be implemented with a iterative function, checking if current indexed slot has a key, deleting nodes and deleting user-given data if `destroy_data` is flagged.
  
```c
void upo_ht_linprob_clear(upo_ht_linprob_t ht, int destroy_data)
{
    if (ht != NULL && ht->slots != NULL)
    {
        size_t i = 0;

        /* For each slot, clear the associated list of collisions */
        for (i = 0; i < ht->capacity; ++i)
        {
            if (ht->slots[i].key != NULL)
            {
                if (destroy_data)
                {
                    free(ht->slots[i].key);
                    free(ht->slots[i].value);
                }
                ht->slots[i].key = NULL;
                ht->slots[i].value = NULL;
                ht->slots[i].tombstone = 0;
            }
        }
        ht->size = 0;
    }
}
```

It's important to initialize `key` and `value` to `NULL` to avoid warnings or unexpected behavior when comparing keys.

### Put node into table

Adds an element to the given hash table (respecting hash table structure and collision avoidance technique), inserting on hash address if available.

If given hash cell is free, assigns the given key and value to the slot ones, otherwise, changes the value returning the old value.

```c
void *upo_ht_linprob_put(upo_ht_linprob_t ht, void *key, void *value);
```

This function is made by two sections:

- Section 1:
  - the current slot is full but keys are different or the current slot tombstone is true.
  - sets a flag and saves the hash of the deleted slot (deleted: `tombstone = 1`).
- Section 2:
  - if the key of the current slot is `NULL`, checks if a tombstone was found (eventually assigning the `hash_tomb` to `hash`) and stores `key` and `value` there.
  - otherwise reads the stored value in `old_value` and replaces it with the given one.
  
```c
void *upo_ht_linprob_put(upo_ht_linprob_t ht, void *key, void *value)
{
    if (ht == NULL)
        return NULL;
    void *old_value = NULL;

    if (upo_ht_linprob_load_factor(ht) >= 0.5)
        upo_ht_linprob_resize(ht, ht->capacity * 2);

    upo_ht_hasher_t hasher = ht->key_hash;
    upo_ht_comparator_t cmp = ht->key_cmp;
    size_t hash = hasher(key, ht->capacity);
    size_t hash_tomb = 0;
    int found_tomb = 0;
    //while key in the current hash is not null and comparison function returns a value that's not 0 or has tombstone true
    while ((ht->slots[hash].key != NULL && cmp(key, ht->slots[hash].key) != 0) || ht->slots[hash].tombstone)
    {
        //if current hash has tombstone set to true and tombstone not found
        if (ht->slots[hash].tombstone && !found_tomb)
        {
            found_tomb = 1;
            hash_tomb = hash;
        }
        //next hash
        hash = (hash + 1) % ht->capacity;
    }
    if (ht->slots[hash].key == NULL)
    {
        if (found_tomb)
            hash = hash_tomb;
        ht->slots[hash].key = key;
        ht->slots[hash].value = value;
        ht->slots[hash].tombstone = 0;
        ht->size += 1;
    }
    else
    {
        old_value = ht->slots[hash].value;
        ht->slots[hash].value = value;
    }
    return old_value;
}
```

### Insert node into table

Adds an element to the given hash table (respecting hash table structure and collision avoidance technique), inserting on hash address if available.

If given hash cell is free, assigns the given key and value to the slot ones, otherwise, no changes are made.

```c
void upo_ht_linprob_insert(upo_ht_linprob_t ht, void *key, void *value);
```

Like the put function, this function is made by two sections:

- Section 1:
  - the current slot is full but keys are different or the current slot tombstone is true.
  - sets a flag and saves the hash of the deleted slot (deleted: `tombstone = 1`).
- Section 2:
  - if the key of the current slot is `NULL`, checks if a tombstone was found (eventually assigning the `hash_tomb` to `hash`) and stores `key` and `value` there.

```c
void upo_ht_linprob_insert(upo_ht_linprob_t ht, void *key, void *value)
{
    if (ht == NULL)
        return;
    if (upo_ht_linprob_load_factor(ht) >= 0.5)
        upo_ht_linprob_resize(ht, ht->capacity * 2);

    upo_ht_hasher_t hasher = ht->key_hash;
    upo_ht_comparator_t cmp = ht->key_cmp;
    size_t hash = hasher(key, ht->capacity);
    size_t hash_tomb = 0;
    int found_tomb = 0;
    while ((ht->slots[hash].key != NULL && cmp(key, ht->slots[hash].key) != 0) || ht->slots[hash].tombstone)
    {
        if (ht->slots[hash].tombstone && !found_tomb)
        {
            found_tomb = 1;
            hash_tomb = hash;
        }
        hash = (hash + 1) % ht->capacity;
    }
    if (ht->slots[hash].key == NULL)
    {
        if (found_tomb)
            hash = hash_tomb;
        ht->slots[hash].key = key;
        ht->slots[hash].value = value;
        ht->slots[hash].tombstone = 0;
        ht->size += 1;
    }
}
```

### Get a value by key

Returns the value of the given key in the given hash table.

```c
void *upo_ht_linprob_get(const upo_ht_linprob_t ht, const void *key);
```

Very similar to the insert one (structure), this function searches for an hash which is equal to the given key, returning value if the slot exists otherwise `NULL`.

```c
void *upo_ht_linprob_get(const upo_ht_linprob_t ht, const void *key)
{
    if (ht == NULL)
        return NULL;
    upo_ht_hasher_t hasher = ht->key_hash;
    upo_ht_comparator_t cmp = ht->key_cmp;
    size_t hash = hasher(key, ht->capacity);
    while ((ht->slots[hash].key != NULL && cmp(key, ht->slots[hash].key) != 0) || ht->slots[hash].tombstone)
        hash = (hash + 1) % ht->capacity;
    if (ht->slots[hash].key != NULL)
        return ht->slots[hash].value;
    return NULL;
}
```

### Contains

Returns if the given hash table contains the given key.

```c
int upo_ht_linprob_contains(const upo_ht_linprob_t ht, const void *key);
```

Literally the same implementation of the get function, but returning 1 if the given key is found, otherwise 0.

```c
int upo_ht_linprob_contains(const upo_ht_linprob_t ht, const void *key)
{
    if (ht == NULL)
        return 0;
    upo_ht_hasher_t hasher = ht->key_hash;
    upo_ht_comparator_t cmp = ht->key_cmp;
    size_t hash = hasher(key, ht->capacity);
    while ((ht->slots[hash].key != NULL && cmp(key, ht->slots[hash].key) != 0) || ht->slots[hash].tombstone)
        hash = (hash + 1) % ht->capacity;
    if (ht->slots[hash].key != NULL)
        return 1;
    return 0;
}
```

### Delete value

Deletes the given key in the given hash table, deleting user-given data if `destroy_data` is flagged.

```c
void upo_ht_linprob_delete(upo_ht_linprob_t ht, const void *key, int destroy_data);
```

Like the contains function, searches for an hash which is equal to the given key, setting its tombstone to true if exists.

```c
void upo_ht_linprob_delete(upo_ht_linprob_t ht, const void *key, int destroy_data)
{
    if (ht == NULL)
        return;
    upo_ht_hasher_t hasher = ht->key_hash;
    upo_ht_comparator_t cmp = ht->key_cmp;
    size_t hash = hasher(key, ht->capacity);
    while ((ht->slots[hash].key != NULL && cmp(key, ht->slots[hash].key) != 0) || ht->slots[hash].tombstone)
        hash = (hash + 1) % ht->capacity;
    if (ht->slots[hash].key != NULL)
    {
        if (destroy_data)
        {
            free(ht->slots[hash].key);
            free(ht->slots[hash].value);
        }
        ht->slots[hash].key = NULL;
        ht->slots[hash].value = NULL;
        ht->slots[hash].tombstone = 1;
        if (upo_ht_linprob_load_factor(ht) <= 0.125)
            upo_ht_linprob_resize(ht, ht->capacity / 2);
        ht->size -= 1;
    }
}
```

### Hash table size

Returns the number of nodes stored in the given hash table.

```c
size_t upo_ht_linprob_size(const upo_ht_linprob_t ht);
```

Implemented as an iterative check on every key not equal to `NULL`.
  
```c
size_t upo_ht_linprob_size(const upo_ht_linprob_t ht)
{
    if (ht == NULL)
        return 0;
    size_t size = 0;
    for (size_t i = 0; i < ht->capacity; i++)
    {
        if (ht->slots[i].key != NULL)
            size++;
    }
    return size;
}
```

### Is hash table empty?

Tells if the given hash table is empty.

```c
int upo_ht_linprob_is_empty(const upo_ht_linprob_t ht);
```

**IMPORTANT**: requires size function to work properly.

Conditional return based on hash table size, if is not empty return 0, otherwise 1.
  
```c
int upo_ht_linprob_is_empty(const upo_ht_linprob_t ht)
{
    return upo_ht_linprob_size(ht) == 0 ? 1 : 0;
}
```

### Hash table capacity

Returns how many keys can be stored in the given table.

```c
size_t upo_ht_linprob_capacity(const upo_ht_linprob_t ht);
```

Implemented as a simple conditional return, returning capacity it `ht` is not `NULL`, otherwise 0.

```c
size_t upo_ht_linprob_capacity(const upo_ht_linprob_t ht)
{
    return (ht != NULL) ? ht->capacity : 0;
}
```

### Hash table load factor

Returns the occupation ratio dividing size with capacity.

```c
double upo_ht_linprob_load_factor(const upo_ht_linprob_t ht);
```

Returns the result given by size divided by capacity.

Common values:

- <= 0.125: the hash table should be reduced (capacity / 2)
- \>= 0.5: the hash table should be doubled (capacity * 2)

```c
double upo_ht_linprob_load_factor(const upo_ht_linprob_t ht)
{
    return upo_ht_linprob_size(ht) / (double)upo_ht_linprob_capacity(ht);
}
```

### Resize hash table

Resizes the given hash table with the given size.

```c
//Available in private header hashtable_private.h
static void upo_ht_linprob_resize(upo_ht_linprob_t ht, size_t n);
```

Built-in function (originally available in toolkit and implemented by teacher).

Full description available in the following code.

```c
void upo_ht_linprob_resize(upo_ht_linprob_t ht, size_t n)
{
    /* preconditions */
    assert(n > 0);

    if (ht != NULL)
    {
        /* The hash table must be rebuilt from scratch since the hash value of
         * keys will be in general different (due to the change in the
         * capacity). */

        size_t i = 0;
        upo_ht_linprob_t new_ht = NULL;

        /* Create a new temporary hash table */
        new_ht = upo_ht_linprob_create(n, ht->key_hash, ht->key_cmp);
        if (new_ht == NULL)
        {
            perror("Unable to allocate memory for slots of the Hash Table with Separate Chaining");
            abort();
        }

        /* Put in the temporary hash table the key-value pairs stored in the
         * hash table to resize.
         * Note: by calling function 'put' we are also rehashing the keys
         * according to the new capacity. */
        for (i = 0; i < ht->capacity; ++i)
        {
            if (ht->slots[i].key != NULL)
            {
                upo_ht_linprob_put(new_ht, ht->slots[i].key, ht->slots[i].value);
            }
        }

        /* Copy the new slots in the old hash table.
         * To do so we use a trick that avoids to loop for each key-value pair:
         * swap the array of slots, the size and the capacity between new and
         * old hash tables.
         * This way the memory that was allocated for ht is moved to new_ht and
         * is deallocated when new_ht is destroyed. */
        upo_swap(&ht->slots, &new_ht->slots, sizeof ht->slots);
        upo_swap(&ht->capacity, &new_ht->capacity, sizeof ht->capacity);
        upo_swap(&ht->size, &new_ht->size, sizeof ht->size);

        /* Destroy temporary hash table */
        upo_ht_linprob_destroy(new_ht, 0);
    }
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
upo_ht_key_list_t upo_ht_linprob_keys(const upo_ht_linprob_t ht);
```

Using the hash table structure, you need to iterate on the whole hash table to find the keys.

Implemented as a simple iteration for the whole capacity, adding a node with `upo_ht_build_key_list` function to the key list.

**IMPORTANT**: requires `upo_ht_build_key_list` function.

```c
upo_ht_key_list_t upo_ht_linprob_keys(const upo_ht_linprob_t ht)
{
    if (ht == NULL)
        return NULL;
    upo_ht_key_list_t list = NULL;
    for (size_t i = 0; i < ht->capacity; i++)
    {
        if (ht->slots[i].key != NULL)
            upo_ht_build_key_list(ht->slots[i].key, &list);
    }
    return list;
}
```

### Traverse hash table

Traverses in the given hash table.

Performs an acton with the given `visitor` and `visit_context`.

```c
void upo_ht_linprob_traverse(const upo_ht_linprob_t ht, upo_ht_visitor_t visit, void *visit_context);
```

For each node containing a key, the function performs a visit with the given visitor function

```c
void upo_ht_linprob_traverse(const upo_ht_linprob_t ht, upo_ht_visitor_t visit, void *visit_context)
{
    for (size_t i = 0; i < ht->capacity; i++)
    {
        if (ht->slots[i].key != NULL)
            visit(ht->slots[i].key, ht->slots[i].value, visit_context);
    }
}
```

### Merge hash tables

Merges a source hash table into the destination one.

```c
void upo_ht_linprob_merge(upo_ht_linprob_t dest_ht, const upo_ht_linprob_t src_ht);
```

**IMPORTANT**: requires insert function.

This function iterates on source hash table, inserting in the destination one keys with insert function.

```c
void upo_ht_linprob_merge(upo_ht_linprob_t dest_ht, const upo_ht_linprob_t src_ht)
{
    if (dest_ht == NULL || src_ht == NULL)
        return;

    for (size_t i = 0; i < src_ht->capacity; i++)
        if (src_ht->slots[i].key != NULL)
            upo_ht_linprob_insert(dest_ht, src_ht->slots[i].key, src_ht->slots[i].value);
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
Merge | linear in the number `n` of elements in source hash table, `O(n)`

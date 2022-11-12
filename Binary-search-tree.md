# Binary search tree

Binary search tree is a standard data structure, used for priorities in many priority queue operations (traversing the BST) and in many sorting applications (tree sort or used by quicksort).

## Implementation

In this repository, the API function signature states:

Public header:

```c
//Binary search tree type definition
typedef struct upo_bst_s* upo_bst_t;

//Pointer to comparator
typedef int (*upo_bst_comparator_t)(const void*, const void*);

//Example of comparator
int int_compare(const void *a, const void *b)
{
    const int *aa = a;
    const int *bb = b;

    return (*aa > *bb) - (*aa < *bb);
}
```

Private header:

```c
//BST structure
struct upo_bst_s
{
    upo_bst_node_t *root;
    upo_bst_comparator_t key_cmp;
};

//Node type definition 
typedef struct upo_bst_node_s *upo_bst_node_t;

//Node structure
struct upo_bst_node_s
{
    void *key;
    void *value;
    upo_bst_node_t *left;
    upo_bst_node_t *right;
};
```

## Supported operations

The requirements are met when all declared functions in `bst.h` file are correctly implemented.

### Create binary search tree

Creates a brand new binary search tree, with the given key comparison function.

```c
upo_bst_t upo_bst_create(upo_bst_comparator_t key_cmp);
```

Can be implemented with a simple malloc function sizing memory around `struct upo_bst_s`

```c
//Advice: you can cast it into upo_bst_t
upo_bst_t tree = malloc(sizeof(struct upo_bst_s));
```

**IMPORTANT**:
It's also important to set `tree->root` to `NULL` and `tree->key_cmp` referencing `key_cmp`.

Not setting `tree->root` leads to warnings and unexpected behavior.

Not setting `tree->key_cmp` leads to errors because it's used to compare values and keys in the given tree.

### Destroy tree

Destroys the given tree.

```c
void upo_bst_destroy(upo_bst_t tree, int destroy_data);
```

Can be implemented as a clear function, then freeing the tree pointer.

**IMPORTANT**: Requires clear function.

```c
void upo_bst_destroy(upo_bst_t tree, int destroy_data)
{
    if (tree != NULL)
    {
        upo_bst_clear(tree, destroy_data);
        free(tree);
    }
}
```

### Clear tree

Clears the tree, deleting user-given data if `destroy_data` is flagged.

```c
void upo_bst_clear(upo_bst_t tree, int destroy_data);
```

Can be implemented with a recursive function, checking if binary tree is empty, deleting nodes and deleting user-given data if `destroy_data` is flagged.
  
```c
//Clear function driver
void upo_bst_clear(upo_bst_t tree, int destroy_data)
{
    if (tree != NULL)
    {
        upo_bst_clear_impl(tree->root, destroy_data);
        tree->root = NULL;
    }
}

/* Recursive function.
 * 
 * Visits the given tree node by node, deleting nodes backwards. 
 */
void upo_bst_clear_impl(upo_bst_node_t *node, int destroy_data)
{
    if (node != NULL)
    {
        upo_bst_clear_impl(node->left, destroy_data);
        upo_bst_clear_impl(node->right, destroy_data);

        if (destroy_data)
        {
            free(node->key);
            free(node->value);
        }

        free(node);
    }
}
```

### Implementation-dependent node creation function

BST needs a special function to create a new node and handle it properly:

```c
void *upo_bst_node_create(void *key, void *value);
```

It's implemented as a simple malloc, setting `key` and `value` to given values and `left` and `right` to `NULL`.

```c
void *upo_bst_node_create(void *key, void *value)
{
    upo_bst_node_t *node = NULL;
    node = malloc(sizeof(struct upo_bst_node_s));
    node->key = key;
    node->value = value;
    node->left = NULL;
    node->right = NULL;
    return node;
}
```

### Put node into tree

Adds an element to the given tree (respecting tree structure), inserting on left if `key_cmp` returns a value less than zero, on right if `key_cmp` returns a value greater than zero.

If node doesn't exist in the given tree, calls the node creation function, otherwise, changes the value returning the old value.

```c
void *upo_bst_put(upo_bst_t tree, void *key, void *value);
```

Calls the node creation function when needed, otherwise traverses the tree using the key comparison function.

If the given key equals an already existing key, the function replaces the value, saving the old value reference into `oldvalue`.
  
```c
void *upo_bst_put(upo_bst_t tree, void *key, void *value)
{
    void *oldvalue = NULL;
    tree->root = upo_bst_put_impl(tree->root, key, value, oldvalue, tree->key_cmp);
    return oldvalue;
}

void *upo_bst_put_impl(upo_bst_node_t *node, void *key, void *value, void *oldvalue, upo_bst_comparator_t cmp)
{
    oldvalue = NULL;
    if (node == NULL)
        return upo_bst_node_create(key, value);
    else if (cmp(key, node->key) < 0)
        node->left = upo_bst_put_impl(node->left, key, value, oldvalue, cmp);
    else if (cmp(key, node->key) > 0)
        node->right = upo_bst_put_impl(node->right, key, value, oldvalue, cmp);
    else
    {
        oldvalue = node->value;
        node->value = value;
    }
    return node;
}
```

### Insert node into tree

Adds an element to the given tree (respecting tree structure), inserting on left if `key_cmp` returns a value less than zero, on right if `key_cmp` returns a value greater than zero.

If node doesn't exist in the given tree, calls the node creation function, otherwise, no changes are made.

```c
void upo_bst_insert(upo_bst_t tree, void *key, void *value);
```

Like the put function, the insert one is pratically the same implementation without the last `else` statement, so if a key is already in the tree, no changes are made to the tree.

```c
void upo_bst_insert(upo_bst_t tree, void *key, void *value)
{
    tree->root = upo_bst_insert_impl(tree->root, key, value, tree->key_cmp);
}

void *upo_bst_insert_impl(upo_bst_node_t *node, void *key, void *value, upo_bst_comparator_t cmp)
{
    if (node == NULL)
        return upo_bst_node_create(key, value);
    else if (cmp(key, node->key) < 0)
        node->left = upo_bst_insert_impl(node->left, key, value, cmp);
    else if (cmp(key, node->key) > 0)
        node->right = upo_bst_insert_impl(node->right, key, value, cmp);

    return node;
}
```

### Get a value by key

Returns the value of the given key in the given tree.

```c
void *upo_bst_get(const upo_bst_t tree, const void *key);
```

Like any other function in this ADT, every function visits the tree, searching for the given key and then returning the `node->value`.

```c
void *upo_bst_get(const upo_bst_t tree, const void *key)
{
    upo_bst_node_t *node = upo_bst_get_impl(tree->root, key, tree->key_cmp);

    if (node != NULL)
        return node->value;
    return NULL;
}

void *upo_bst_get_impl(upo_bst_node_t *node, const void *key, upo_bst_comparator_t cmp)
{
    if (node == NULL)
        return NULL;

    if (cmp(key, node->key) < 0)
        return upo_bst_get_impl(node->left, key, cmp);
    else if (cmp(key, node->key) > 0)
        return upo_bst_get_impl(node->right, key, cmp);
    else
        return node;
}
```

### Contains

Returns if the given tree contains the given key.

```c
int upo_bst_contains(const upo_bst_t tree, const void *key);
```

**IMPORTANT**: requires the get implementation to check if the key is contained.

```c
int upo_bst_contains(const upo_bst_t tree, const void *key)
{
    if (tree == NULL)
        return 0;

    if (upo_bst_get_impl(tree->root, key, tree->key_cmp) != NULL)
        return 1;
    return 0;
}
```

### Delete

Deletes the given key in the given node.

```c
void upo_bst_delete(upo_bst_t tree, const void *key, int destroy_data);
```

Deleting a node in a BST is a very complex operation and this function requires 3 subfunctions:

- `upo_bst_delete_impl`: compares nodes, searching for the given key in the tree recursively.
- `upo_bst_delete_1c_impl`: deletes a node with one child only (1c stands for one child).
- `upo_bst_delete_2c_impl`: deletes a node with two children only (2c stands for two children), can be implemented deleting min or max.
- `upo_bst_destroy_node`: destroys the given node and user-given data if `destroy_data` is flagged.

```c
void upo_bst_destroy_node(upo_bst_node_t *node, int destroy_data)
{
    if (node == NULL)
        return;

    if (destroy_data)
    {
        free(node->key);
        free(node->value);
    }
    free(node);
}

/** Deletes a node with two children, can be implemented in 2 ways:
 *  - selecting max and appending left child
 *  - selecting min and appending right child
 */
void *upo_bst_delete_2c_impl(upo_bst_node_t *node, int destroy_data, upo_bst_comparator_t cmp)
{
    upo_bst_node_t *temp = upo_bst_max_impl(node->left);
    node->key = temp->key;
    node->value = temp->value;
    node->left = upo_bst_delete_impl(node->left, temp->key, destroy_data, cmp);
    return node;
}

// Deletes a node checking where is the node child (left or right)
void *upo_bst_delete_1c_impl(upo_bst_node_t *node, int destroy_data)
{
    upo_bst_node_t *temp = node;
    if (node->left != NULL)
        node = node->left;
    else
        node = node->right;
    upo_bst_destroy_node(temp, destroy_data);
    return node;
}

//Compares keys and chooses what approach should be used
void *upo_bst_delete_impl(upo_bst_node_t *node, const void *key, int destroy_data, upo_bst_comparator_t cmp)
{
    if (node == NULL)
        return NULL;

    if (cmp(key, node->key) < 0) //key is less than node->key
        node->left = upo_bst_delete_impl(node->left, key, destroy_data, cmp);
    else if (cmp(key, node->key) > 0) //key is greater than node->key
        node->right = upo_bst_delete_impl(node->right, key, destroy_data, cmp);
    else if (node->left != NULL && node->right != NULL) //node has two children
        node = upo_bst_delete_2c_impl(node, destroy_data, cmp);
    else //node has one child
        node = upo_bst_delete_1c_impl(node, destroy_data);
    return node;
}

//Public delete function
void upo_bst_delete(upo_bst_t tree, const void *key, int destroy_data)
{
    if(tree == NULL || tree->root == NULL)
        return;

    tree->root = upo_bst_delete_impl(tree->root, key, destroy_data, tree->key_cmp);
}
```

### Tree size

Returns the number of nodes stored in the given tree.

```c
size_t upo_bst_size(const upo_bst_t tree);
```

Implemented as a recursive tree visit, counting tree nodes.
  
```c
size_t upo_bst_size(const upo_bst_t tree)
{
    if (tree == NULL)
    {
        return 0;
    }
    return upo_bst_size_impl(tree->root);
}

size_t upo_bst_size_impl(upo_bst_node_t *node)
{
    if (node == NULL)
    {
        return 0;
    }
    return 1 + upo_bst_size_impl(node->left) + upo_bst_size_impl(node->right);
}
```

### Is binary tree empty?

Tells if the given tree is empty.

```c
int upo_bst_is_empty(const upo_bst_t tree);
```

Implemented checking if `tree` or `tree->root` are `NULL`, returning 1 if it's empty, 0 otherwise.
  
```c
int upo_bst_is_empty(const upo_bst_t tree)
{
    if (tree == NULL)
        return 1;
    if (tree->root == NULL)
        return 1;
    return 0;
}
```

### Tree height

Tells how tall the given tree is.

```c
size_t upo_bst_height(const upo_bst_t tree);
```

Implemented as a recursive function, checks if the current `node` is `NULL` or is a leaf.

```c
size_t upo_bst_height(const upo_bst_t tree)
{
    return upo_bst_height_impl(tree->root);
}

size_t upo_bst_height_impl(upo_bst_node_t *node)
{
    // Checking if node is null or leaf
    if (node == NULL || upo_bst_is_leaf_impl(node))
        return 0;
    // Calculating height
    size_t left = upo_bst_height_impl(node->left);
    size_t right = upo_bst_height_impl(node->right);
    return 1 + (left > right ? left : right);
}
```

### Traverse tree in order

Traverses the tree, using depth-first approach, from minimum to maximum key, visiting, in order, from the left subtree to the right subtree, traversing the root.

```c
void upo_bst_traverse_in_order(const upo_bst_t tree, upo_bst_visitor_t visit, void *visit_context);
```

**IMPORTANT**: this function needs a type definition `upo_bst_visitor_t`

```c
typedef void (*upo_bst_visitor_t)(void*, void*, void*);
```

Implemented as a recursive function, visiting:

- Left subtree (recursively)
- Visits node with a visitor
- Right subtree (recursively)

```c
void upo_bst_traverse_in_order(const upo_bst_t tree, upo_bst_visitor_t visit, void *visit_context)
{
    upo_bst_traverse_in_order_impl(tree->root, visit, visit_context);
}

void upo_bst_traverse_in_order_impl(upo_bst_node_t *node, upo_bst_visitor_t visit, void *visit_context)
{
    if (node != NULL)
    {
        upo_bst_traverse_in_order_impl(node->left, visit, visit_context);
        visit(node->key, node->value, visit_context);
        upo_bst_traverse_in_order_impl(node->right, visit, visit_context);
    }
}
```

## Advanced operations

### Min

Returns the key of the minimum element in the given tree.

```c
void* upo_bst_min(const upo_bst_t tree);
```

Using the binary search tree structure, which is a sorted structure, minimum value can be found traversing the tree in the left subtree, searching for the left-most node of the subtree.

```c
void *upo_bst_min(const upo_bst_t tree)
{
    if (tree == NULL)
        return NULL;
    if (tree->root == NULL)
        return NULL;

    return upo_bst_min_impl(tree->root);
}

void *upo_bst_min_impl(upo_bst_node_t *node)
{
    if (node == NULL)
        return NULL;
    else if (node->left != NULL)
        return upo_bst_min_impl(node->left);
    else
        return node;
}
```

### Max

Returns the key of the maximum element in the given tree.

```c
void* upo_bst_max(const upo_bst_t tree);
```

Using the binary search tree structure, which is a sorted structure, maximum value can be found traversing the tree in the right subtree, searching for the right-most node of the subtree.

```c
void *upo_bst_max(const upo_bst_t tree)
{
    if (tree == NULL)
        return NULL;
    if (tree->root == NULL)
        return NULL;

    return upo_bst_max_impl(tree->root);
}

void *upo_bst_max_impl(upo_bst_node_t *node)
{
    if (node == NULL)
        return NULL;
    else if (node->right != NULL)
        return upo_bst_max_impl(node->right);
    else
        return node;
}
```

### Delete min

Deletes the minimum key from the given tree.

```c
void upo_bst_delete_min(upo_bst_t tree, int destroy_data);
```

**IMPORTANT**: requires min function and delete implementation function.

This function uses `upo_bst_min` function to get minimum value and then using `upo_bst_delete_impl` to delete node.

```c
void upo_bst_delete_min(upo_bst_t tree, int destroy_data)
{
    if (tree == NULL)
        return;
    if (tree->root == NULL)
        return;
    void *min = upo_bst_min(tree);
    tree->root = upo_bst_delete_impl(tree->root, min, destroy_data, tree->key_cmp);
}
```

### Delete max

Deletes the maximum key from the given tree.

```c
void upo_bst_delete_max(upo_bst_t tree, int destroy_data);
```

**IMPORTANT**: requires max function and delete implementation function.

This function uses `upo_bst_max` function to get maximum value and then using `upo_bst_delete_impl` to delete node.

```c
void upo_bst_delete_max(upo_bst_t tree, int destroy_data)
{
    if (tree == NULL)
        return;
    if (tree->root == NULL)
        return;
    void *max = upo_bst_max(tree);
    tree->root = upo_bst_delete_impl(tree->root, max, destroy_data, tree->key_cmp);
}
```

### Floor

Returns the largest key in the given tree which is less than or equal to the give key, otherwise `NULL`.

```c
void* upo_bst_floor(const upo_bst_t tree, const void *key);
```

Implemented as a recursive function, searching for a key less than or equal to the given key.

```c
void *upo_bst_floor(const upo_bst_t tree, const void *key)
{
    if (tree == NULL)
        return NULL;

    if (tree->root == NULL)
        return NULL;

    upo_bst_node_t *node = upo_bst_floor_impl(tree->root, tree->key_cmp, key);
    return (node != NULL) ? node->key : NULL;
}

void *upo_bst_floor_impl(upo_bst_node_t *node, upo_bst_comparator_t cmp, const void *key)
{
    if (node == NULL)
        return NULL;
    if (cmp(node->key, key) > 0) //if actual node key is greater than given key go left
        return upo_bst_floor_impl(node->left, cmp, key);
    else if (cmp(node->key, key) < 0) //if actual node key is less than given key go right
    {
        // IMPORTANT: this code permits to maintain the floor value
        upo_bst_node_t *fl = upo_bst_floor_impl(node->right, cmp, key);
        return fl != NULL ? fl : node;
    }
    else //if given key is equal to node key return node
        return node;
}
```

### Ceiling

Returns the largest key in the given tree which is greater than or equal to the give key, otherwise `NULL`.

```c
void* upo_bst_ceiling(const upo_bst_t tree, const void *key);
```

Implemented as a recursive function, searching for a key greater than or equal to the given key.

```c
void *upo_bst_ceiling(const upo_bst_t tree, const void *key)
{
    if (tree == NULL)
        return NULL;

    if (tree->root == NULL)
        return NULL;

    upo_bst_node_t *node = upo_bst_ceiling_impl(tree->root, tree->key_cmp, key);
    return (node != NULL) ? node->key : NULL;
}

void *upo_bst_ceiling_impl(upo_bst_node_t *node, upo_bst_comparator_t cmp, const void *key)
{
    if (node == NULL)
        return NULL;
    if (cmp(node->key, key) < 0) //if actual node key is greater than given key go right
        return upo_bst_ceiling_impl(node->right, cmp, key);
    else if (cmp(node->key, key) > 0) //if actual node key is less than given key go left
    {
        // IMPORTANT: this code permits to maintain the ceiling value
        upo_bst_node_t *cl = upo_bst_ceiling_impl(node->left, cmp, key);
        return cl != NULL ? cl : node;
    }
    else //if given key is equal to node key return node
        return node;
}
```

### Keys range

Returns a linked list with all the keys in the given range between `low_key` and `high_key` in the given tree.

```c
upo_bst_key_list_t upo_bst_keys_range(const upo_bst_t tree, const void *low_key, const void *high_key);
```

Implemented as a recursive visit function, checking if every key is between `low_key` and `high_key`, if `cmp` returns a true result, the function allocates a new list node and sets the key.

```c
upo_bst_key_list_t upo_bst_keys_range(const upo_bst_t tree, const void *low_key, const void *high_key)
{
    if (tree == NULL)
        return NULL;

    upo_bst_key_list_t list = NULL;
    upo_bst_keys_range_impl(tree->root, &list, tree->key_cmp, low_key, high_key);
    return list;
}

void upo_bst_keys_range_impl(const upo_bst_node_t *node, upo_bst_key_list_t *list, upo_bst_comparator_t cmp, const void *low_key, const void *high_key)
{
    if (node == NULL)
        return;
    upo_bst_keys_range_impl(node->left, list, cmp, low_key, high_key);
    if ((cmp(node->key, low_key) >= 0) && (cmp(node->key, high_key) <= 0))
    {
        upo_bst_key_list_node_t *list_node = malloc(sizeof(upo_bst_key_list_node_t));
        list_node->key = node->key;
        list_node->next = *list;
        *list = list_node;
    }
    upo_bst_keys_range_impl(node->right, list, cmp, low_key, high_key);
}
```

### Keys

Returns a linked list with all the keys in the given tree.

```c
upo_bst_key_list_t upo_bst_keys(const upo_bst_t tree);
```

Implemented as a complete visit, adding a node for each encountered key.

```c
upo_bst_key_list_t upo_bst_keys(const upo_bst_t tree)
{
    if (tree == NULL)
        return NULL;
    if (tree->root == NULL)
        return NULL;
    upo_bst_key_list_t list = NULL;
    upo_bst_keys_impl(tree->root, &list);
    return list;
}

//It's FUNDAMENTAL to get a pointer to the list pointer
void upo_bst_keys_impl(const upo_bst_node_t *node, upo_bst_key_list_t *list)
{
    if (node == NULL)
        return;
    upo_bst_keys_impl(node->left, list);
    upo_bst_key_list_node_t *list_node = malloc(sizeof(upo_bst_key_list_node_t));
    list_node->key = node->key;
    list_node->next = *list;
    *list = list_node;
    upo_bst_keys_impl(node->right, list);
}
```

### Is BST

Checks if the given tree is a binary search tree, between `min_key` and `max_key`, returning 1 if the given tree is a BST, otherwise 0.

```c
int upo_bst_is_bst(const upo_bst_t tree, const void *min_key, const void *max_key);
```

Implemented as a recursive tree visit, checks if each node is between `min_key` and `max_key` and then comparing if value remains true.

```c
int upo_bst_is_bst(const upo_bst_t tree, const void *min_key, const void *max_key)
{
    if (tree == NULL)
        return 1;
    return upo_bst_is_bst_impl(tree->root, min_key, max_key, tree->key_cmp);
}

int upo_bst_is_bst_impl(upo_bst_node_t *node, const void *min_key, const void *max_key, upo_bst_comparator_t cmp)
{
    if (node == NULL)
        return 1;

    int value = 1;
    if (cmp(node->key, min_key) > 0 && cmp(node->key, max_key) < 0)
    {
        value &= upo_bst_is_bst_impl(node->left, min_key, node->key, cmp);
        if (value)
            value &= upo_bst_is_bst_impl(node->right, node->key, max_key, cmp);
        return value;
    }
    return 0;
}
```

### Rank

Returns the rank of the given key, returning how many keys ar less than the given key:

e.g.: in a BST containing nodes 1 2 3 4, rank of 3 is 2 [1,2]

```c
size_t upo_bst_rank(const upo_bst_t tree, const void *key);
```

Implemented as a recursive node visit, avoiding nodes with key greater than the given one.

```c
size_t upo_bst_rank(const upo_bst_t tree, const void *key)
{
    return upo_bst_rank_impl(tree->root, key, tree->key_cmp);
}

size_t upo_bst_rank_impl(upo_bst_node_t *node, const void *key, upo_bst_comparator_t cmp)
{
    if (node == NULL)
        return 0;

    if (cmp(node->key, key) < 0)
        return 1 + upo_bst_rank_impl(node->left, key, cmp) + upo_bst_rank_impl(node->right, key, cmp);

    return upo_bst_rank_impl(node->left, key, cmp);
}
```

### Predecessor

Returns the predecessor key for the given tree.

```c
void* upo_bst_predecessor(const upo_bst_t tree, const void *key);
```

**IMPORTANT**: requires max implementation function

Implemented as a recursive tree visit, resolves the predecessor using the max implementation function when the give key is equal to a node, otherwise exploring recursively.

```c
void *upo_bst_predecessor(const upo_bst_t tree, const void *key)
{
    if (tree == NULL)
        return NULL;
    return upo_bst_predecessor_impl(tree->root, key, tree->key_cmp);
}

void *upo_bst_predecessor_impl(upo_bst_node_t *node, const void *key, upo_bst_comparator_t cmp)
{
    if (node == NULL)
        return NULL;
    if (cmp(node->key, key) == 0)
        return upo_bst_max_impl(node->left);

    else if (cmp(node->key, key) > 0)
        return upo_bst_predecessor_impl(node->left, key, cmp);
    else
    {
        void *previuos = node->key;
        void *result = upo_bst_predecessor_impl(node->right, key, cmp);
        return result != NULL ? result : previuos;
    }
    return node->key;
}
```

### Value depth

Search for a given key, returning the found key and storing its depth in the `depth` variable. If the value cannot be found, returns `depth = -1` and `NULL`.

```c
void* upo_bst_get_value_depth(const upo_bst_t tree, const void *key, long *depth);
```

Implemented as a recursive tree visit, searching for the given key, incrementing `depth` when traversing the tree.

```c
void *upo_bst_get_value_depth(const upo_bst_t tree, const void *key, long *depth)
{
    if (tree == NULL)
    {
        *depth = -1;
        return NULL;
    }

    *depth = 0;
    return upo_bst_get_value_depth_impl(tree->root, key, depth, tree->key_cmp);
}

void *upo_bst_get_value_depth_impl(upo_bst_node_t *node, const void *key, long *depth, upo_bst_comparator_t cmp)
{
    if (node == NULL)
    {
        //node not found
        (*depth) = -1;
        return NULL;
    }

    if (cmp(node->key, key) > 0)
    {
        //current node is greater, go left
        (*depth)++;
        return upo_bst_get_value_depth_impl(node->left, key, depth, cmp);
    }
    else if (cmp(node->key, key) < 0)
    {
        //current node is less, go right
        (*depth)++;
        return upo_bst_get_value_depth_impl(node->right, key, depth, cmp);
    }
    else //node found
        return node->key;
}
```

### Keys less or equal

Returns a linked list containing all the keys less than or equal to the given key, returns an empty list if no keys are less than or equal to `key`.

```c
upo_bst_key_list_t upo_bst_keys_le(const upo_bst_t tree, const void *key);
```

Implemented as a recursive visit, if the current node key is less than or equal to the given key, a new list node is allocated and the key is stored in the list.

```c
upo_bst_key_list_t upo_bst_keys_le(const upo_bst_t tree, const void *key)
{
    upo_bst_key_list_t list = NULL;
    upo_bst_keys_le_impl(tree->root, key, &list, tree->key_cmp);
    return list;
}

//Like the other keys lists, it's fundamental the pointer to the list pointer
void upo_bst_keys_le_impl(upo_bst_node_t *node, const void *key, upo_bst_key_list_t *list, upo_bst_comparator_t cmp)
{
    if (node != NULL)
    {        
        if (cmp(node->key, key) <= 0)
        {
            upo_bst_key_list_node_t *list_node = malloc(sizeof(upo_bst_key_list_node_t));
            list_node->key = node->key;
            list_node->next = *list;
            *list = list_node;
            upo_bst_keys_le_impl(node->right, key, list, cmp);
        }
        upo_bst_keys_le_impl(node->left, key, list, cmp);
    }
}
```

## Available functions complexities

### Basic operations

Function | Worst case complexity
---------|---------
 Create | constant, `O(1)`
 Destroy | linear in the number `n` of elements, `O(n)`
 Clear | linear in the number `n` of elements, `O(n)`
 Put | linear in the number `n` of elements, `O(n)`
 Insert | linear in the number `n` of elements, `O(n)`
 Get | linear in the number `n` of elements, `O(n)`
 Contains | linear in the number `n` of elements, `O(n)`
 Delete | linear in the number `n` of elements, `O(n)`
 Size | linear in the number `n` of elements, `O(n)`
 Height | linear in the number `n` of elements, `O(n)`
 Traverse in order | linear in the number `n` of elements, `O(n)`
 IsEmpty | constant, `O(1)`

### Extra operations

Function | Worst case complexity
---------|---------
Min | linear in the number `n` of elements, `O(n)`
Max | linear in the number `n` of elements, `O(n)`
Delete max | linear in the number `n` of elements, `O(n)`
Delete min | linear in the number `n` of elements, `O(n)`
Floor | linear in the number `n` of elements, `O(n)`
Ceiling | linear in the number `n` of elements, `O(n)`
Keys range | linear in the number `n` of elements, `O(n)`
Keys | linear in the number `n` of elements, `O(n)`
IsBST | linear in the number `n` of elements, `O(n)`
Rank | linear in the number `n` of elements, `O(n)`
Predecessor | linear in the number `n` of elements, `O(n)`
Value depth | linear in the number `n` of elements, `O(n)`
Keys LE (less or equal) | linear in the number `n` of elements, `O(n)`

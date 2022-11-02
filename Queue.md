# Queue

Queue is a standard data structure, used for process scheduling (at operating system level) and packets communication between two host in a network (e.g.: client-server communication).

## Implementation

In this repository, the API function signature states:

Public header:

```c
//Queue type definition
typedef struct upo_queue_s* upo_queue_t;
```

Private header:

```c
//Queue structure
struct upo_queue_s
{
    upo_queue_node_t first;
    upo_queue_node_t last;
    size_t size;
};

//Node type definition 
typedef struct upo_queue_node_s *upo_queue_node_t;

/* Node structure
 * Implemented as a double-linked list.
*/
struct upo_queue_node_s
{
    void *data;
    upo_queue_node_t previous;
    upo_queue_node_t next;
};
```

## Supported operations

The requirements are met when all declared functions in `queue.h` file are correctly implemented.

### Create queue

Creates a brand new queue.

```c
upo_queue_t upo_queue_create();
```

Can be implemented with a simple malloc function sizing memory around `struct upo_queue_s`

```c
//Advice: you can cast it into upo_queue_t
upo_queue_t queue = malloc(sizeof(struct upo_queue_s));
```

**IMPORTANT**:
It's also important to set `queue->first` and `queue->last` to `NULL` and `queue->size` to 0.

Not setting `queue->first` and `queue->last` leads to warnings and unexpected behavior.

### Destroy queue

Destroys the given queue.

```c
void upo_queue_destroy(upo_queue_t queue, int destroy_data);
```

Can be implemented as a clear function, then freeing the queue pointer.

**IMPORTANT**: Requires clear function.

```c
void upo_queue_destroy(upo_queue_t queue, int destroy_data)
{
    if (queue != NULL)
    {
        upo_queue_clear(queue, destroy_data);
        free(queue);
    }
}
```

### Clear queue

Clears the queue, deleting user-given data if `destroy_data` is flagged.

```c
void upo_queue_clear(upo_queue_t queue, int destroy_data);
```

Can be implemented with a `while` statement, checking if queue is empty, deleting nodes and deleting user-given data if `destroy_data` is flagged.
  
```c
while (queue->first != queue->last)
{
    upo_queue_node_t node = queue->last;
    queue->last = node->previous;
    if (destroy_data)
        free(node->data);
    free(node);
    queue->size -= 1;
}
free(queue->first);
queue->size -= 1;
```

### Enqueue into queue

Adds an element to the given queue (respecting queue structure), inserting on tail.

```c
void upo_queue_enqueue(upo_queue_t queue, void *data);
```

Can be implemented with a simple malloc invocation, then settings pointers.

It's important to distinguish if size is 0 or greater than zero, to adjust the enqueue approch.
  
```c
//Allocate memory for new node
upo_queue_node_t node = malloc(sizeof(struct upo_queue_node_s));
//Assign data to data pointer
node->data = data;
//Setting pointers to null
node->next = NULL;
node->previous = NULL;
//Checking size
if (queue->size > 0)
{
    //Adding node to end
    node->previous = queue->last;
    queue->last->next = node;
    queue->last = queue->last->next;
}
else
{
    //Adding node as first element
    queue->first = node;
    queue->last = node;
}
//Incrementing size
queue->size += 1;
```

### Dequeue out of queue

Removes an element to the given queue (respecting queue structure), removing on top.

```c
void upo_queue_dequeue(upo_queue_t queue, int destroy_data);
```

Can be implemented with a simple , then settings pointers.

**IMPORTANT**: requires empty function, because the queue cannot be empty.

```c
upo_queue_node_t node = queue->first;
queue->first = node->next;
if (queue->size == 1)
    queue->first = NULL;
if (destroy_data)
    free(node->data);
free(node);
queue->size -= 1;
```

### Peek first in queue

Returns the first element of the given queue.

```c
void* upo_queue_peek(const upo_queue_t queue);
```

Can be implemented with a simple return statement, returning data pointer.

**IMPORTANT**: requires empty function, because the queue cannot be empty.

```c
return queue->first->data;
```

### Queue size

Returns the number of elements stored in the given queue.

```c
size_t upo_queue_size(const upo_queue_t queue);
```

Can be implemented returning `queue->size` property if `queue` pointer is not `NULL`.
  
```c
if(!upo_queue_is_empty(queue))
    return queue->size;
```

### Is queue empty?

Tells if the given queue is empty.

```c
int upo_queue_is_empty(const upo_queue_t queue);
```

Can be implemented checking `queue->size` property if `queue` pointer is not `NULL`.
  
```c
if(queue != NULL)
    return queue->size > 0 ? 0 : 1;
```

### Available functions complexities

Function | Worst case complexity
---------|---------
 Create | constant, `O(1)`
 Destroy | linear in the number `n` of elements, `O(n)`
 Clear | linear in the number `n` of elements, `O(n)`
 Enqueue | constant, `O(1)`
 Dequeue | constant, `O(1)`
 Peek | constant, `O(1)`
 Size | constant, `O(1)`
 IsEmpty | constant, `O(1)`

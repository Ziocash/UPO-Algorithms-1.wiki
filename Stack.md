# Stack

Stack is an important data structure, used for CPUs call stacks (subroutines memory) and activation records.

## Implementation

In this repository, the API function signature states:

Public header:

```c
//Stack type definition
typedef struct upo_stack_s* upo_stack_t;
```

Private header:

```c
//Node structure
struct upo_stack_node_s
{
    void *data; //Data pointer
    struct upo_stack_node_s *next; //Next node
};

//Node type definition
typedef struct upo_stack_node_s upo_stack_node_t;

//Stack structure
struct upo_stack_s
{
    upo_stack_node_t *top; //Pointer to top element
    size_t size; //Stack size
};
```

## Supported operations

The requirements are met when all declared functions in `stack.h` file are correctly implemented.

### Create stack

Creates a brand new stack.

```c
upo_stack_t upo_stack_create();
```

Can be implemented with a simple malloc function sizing memory around `struct upo_stack_s`

```c
//Advice: you can cast it into upo_stack_t
upo_stack_t stack = malloc(sizeof(struct upo_stack_s));
```

**IMPORTANT**:
It's also important to set `stack->top` to `NULL` and `stack->size` to 0.

Not setting `stack->top` leads to warnings and unexpected behavior.

### Destroy stack

Destroys the given stack.

```c
void upo_stack_destroy(upo_stack_t stack, int destroy_data);
```

Can be implemented as a clear function, then freeing the stack pointer.

**IMPORTANT**: Requires clear function.

```c
void upo_stack_destroy(upo_stack_t stack, int destroy_data)
{
    if (stack != NULL)
    {
        upo_stack_clear(stack, destroy_data);
        free(stack);
    }
}
```

### Push into stack

Adds an element to the given stack (respecting stack structure), inserting on top.

```c
void upo_stack_push(upo_stack_t stack, void *data);
```

Can be implemented with a simple malloc invocation, then settings pointers.
  
```c
//Create a node with stack_node_t 
upo_stack_node_t *node = malloc(sizeof(upo_stack_node_t));
//Check if node is allocated (malloc returns null value if something goes wrong)
if(node == NULL)
{
    perror("Unable to create a stack node: "); 
    abort();
}
//Assign data to temp node
node->data = data;
//Assign stack top to next value
node->next = stack->top;
//Assign node to stack top
stack->top = node;
//Increase size
stack->size += 1;
```

### Pop out of stack

Removes an element to the given stack (respecting stack structure), removing on top.

```c
void upo_stack_pop(upo_stack_t stack, int destroy_data);
```

Can be implemented with a simple node removal, deleting user-given data if `destroy_data` is flagged.

**IMPORTANT**: requires empty function, because the stack cannot be empty.

```c
upo_stack_node_t *node = stack->top;
stack->top = stack->top->next;
stack->size -= 1;
if(destroy_data)
{
    free(node->data);
}
free(node);
```

### Top of stack

Returns the element on top of the given stack.

```c
void* upo_stack_top(const upo_stack_t stack);
```

Can be implemented with a simple return statement, returning data pointer.

**IMPORTANT**: requires empty function, because the stack cannot be empty.

```c
return stack->top->data;
```

### Is stack empty?

Tells if the given stack is empty.

```c
int upo_stack_is_empty(const upo_stack_t stack);
```

Can be implemented checking `stack->size` property if `stack` pointer is not `NULL`.
  
```c
if(stack != NULL)
    return stack->size > 0 ? 0 : 1;
```

### Stack size

Returns the number of elements stored in the given stack.

```c
size_t upo_stack_size(const upo_stack_t stack);
```

Can be implemented returning `stack->size` property if `stack` pointer is not `NULL`.
  
```c
if(!upo_stack_is_empty(stack))
    return stack->size;
```

### Clear stack

Clears the stack, deleting user-given data if `destroy_data` is flagged.

```c
void upo_stack_clear(upo_stack_t stack, int destroy_data);
```

Can be implemented with a `while` statement, checking if stack is empty, deleting nodes and deleting user-given data if `destroy_data` is flagged.
  
```c
while(!upo_stack_is_empty(stack))
{
    upo_stack_node_t *node = stack->top;
    stack->top = stack->top->next;
    stack->size -= 1;
    if(destroy_data)
    {
        free(node->data);
    }
    free(node);
}
```

### Available functions complexities

Function | Worst case complexity
---------|---------
 Create | constant, `O(1)`
 Destroy | linear in the number `n` of elements, `O(n)`
 Push | constant, `O(1)`
 Pop | constant, `O(1)`
 Top | constant, `O(1)`
 IsEmpty | constant, `O(1)`
 Size | constant, `O(1)`
 Clear | linear in the number `n` of elements, `O(n)`

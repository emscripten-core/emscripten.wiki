This is a page for generating glue code out of Webidl.

# C glue
### Union

    UnionType           → "(" UnionMemberType "or" UnionMemberType UnionMemberTypes ")"
    UnionMemberType     → NonAnyType 
                        | UnionType TypeSuffix 
                        | "any" "[" "]" TypeSuffix
    UnionMemberTypes    → "or" UnionMemberType UnionMemberTypes 
                        | ε

will be mapped to

    enum <ParentStruct>UnionType {
    };

    typedef struct _<ParentStruct>Union<Index> {
       <ParentStruct>UnionType type;
    } <ParentStruct>Union<Index>;

    <parent_struct>_union_<Index>_set_data( <ParentStruct>UnionType kind, void* data );

# C++ glue
This is a page for generating glue code out of Webidl.

# C glue
### Union

    UnionType                   → "(" UnionMemberType "or" UnionMemberType UnionMemberTypes ")"
    UnionMemberType             → NonAnyType 
                                | UnionType TypeSuffix 
                                | "any" "[" "]" TypeSuffix
    UnionMemberTypes            → "or" UnionMemberType UnionMemberTypes 
                                | ε
    TypeSuffix                  → "[" "]" TypeSuffix 
                                | "?" TypeSuffixStartingWithArray 
                                | ε
    TypeSuffixStartingWithArray → "[" "]" TypeSuffix 
                                | ε

will be mapped to

    enum <ParentStruct>UnionType {
    };

    typedef struct _<ParentStruct>Union<Index> {
       <ParentStruct>UnionType type;
    } <ParentStruct>Union<Index>;

    <parent_struct>_union_<Index>_set_data( <ParentStruct>UnionType kind, void* data );

### Enumeration

    Enum                → "enum" identifier "{" EnumValueList "}" ";"
    EnumValueList       → string EnumValueListComma
    EnumValueListComma  → "," EnumValueListString 
                        | ε
    EnumValueListString → string EnumValueListComma 
                        | ε

will be mapped to:

    enum Emscripten<Identifier> {
      <string>
    };

    #define EMSCRIPTEN_<IDENTIFIER>_<STRING> "<string>"


# C++ glue
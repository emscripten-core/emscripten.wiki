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

### Dictionary
 
    Dictionary        → "dictionary" identifier Inheritance "{" DictionaryMembers "}" ";"
    DictionaryMembers → ExtendedAttributeList DictionaryMember DictionaryMembers 
                      | ε
    DictionaryMember  → Type identifier Default ";"
    PartialDictionary → "dictionary" identifier "{" DictionaryMembers "}" ";"
    Default           → "=" DefaultValue 
                      | ε
    DefaultValue      →	ConstValue 
                      | string
will be mapped to:
   
    typedef struct _Emscripten<Identifier> {
      Emscripten<Inheritance|emscripten_type_base> __base;
      <DictionaryMember/Type> <DictionaryMember/identifier>;
    } Emscripten<Identifier>;

    Emscripten<Identifier>* emscripten_<identifier>_new  ();
    Emscripten<Identifier>* emscripten_<identifier>_init (Emscripten<Identifier>*);
    void                    emscripten_<identifier>_clear(Emscripten<Identifier>*);
    Emscripten<Identifier>* emscripten_<identifier>_ref  (Emscripten<Identifier>*);
    Emscripten<Identifier>* emscripten_<identifier>_unref(Emscripten<Identifier>*);

# C++ glue
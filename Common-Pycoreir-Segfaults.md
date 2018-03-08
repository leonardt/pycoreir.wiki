1. If you get an error like the following of reusing a typegen name, it's because you are loading a C++ coreir library multiple times. Each time a library is loaded, it creates types for all its generators. You can't have two types of the same name in the same namespace and loading a library twice will do this.
```
ERROR: mapPar_type is already a used typegen name

0   libcoreir.dylib                     0x000000010a85e28b _ZN6CoreIR9Namespace10newTypeGenENSt3__112basic_stringIcNS1_11char_traitsIcEENS1_9allocatorIcEEEENS1_3mapIS7_PNS_9ValueTypeENS1_4lessIS7_EENS5_INS1_4pairIKS7_SA_EEEEEENS1_8functionIFPNS_4TypeEPNS_7ContextENS8_IS7_PNS_5ValueESC_NS5_INSD_ISE_SO_EEEEEEEEE + 251
1   libcoreir-aetherlinglib.dylib       0x000000010b07bf87 _Z29Aetherling_createMapGeneratorPN6CoreIR7ContextE + 4167
2   libcoreir-aetherlinglib.dylib       0x000000010b095ab0 _Z31CoreIRLoadLibrary_aetherlinglibPN6CoreIR7ContextE + 144
3   libcoreir-aetherlinglib.dylib       0x000000010b095a15 CORELoadLibrary_aetherlinglib + 21
4   libffi.6.dylib                      0x000000010a4a6884 ffi_call_unix64 + 76
5   ???                                 0x00007ffee62ddea0 0x0 + 140732760186528
```
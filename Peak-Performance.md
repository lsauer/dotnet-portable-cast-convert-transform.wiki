
For higher performance, one can first directly fetch a converter through the common LINQ query interface and subsequently reference the converter function 
for direct invocation within a loop or other code parts which require attention towards performance.  
Additionally, for performance-critical code part you may want to explicitly invoke the converter, bypassing the library altogether and enable compiler-inlining via  
`[MethodImpl(MethodImplOptions.AggressiveInlining)]`.

This doc is WIP!

There are several terms to designate both reading and writing :
- Read : unpack, unbundle, extract, (wcc_lite)splitcache
- Write : pack, bundle, compress, (wcc_lite)buildcache

Following table shows how raw game files that you can find in your game directory are handled by both tools currently.
It includes sizes and numbers for vanilla game files, so as getting a hold of the proportions.

|                 |                |             |            |      |       |      |       | 
|-----------------|----------------|-------------|------------|------|-------|------|-------| 
|                 |                |             |            | Wkit | Wkit  | Wcc  | Wcc   | 
| Archive type 1  | Archive type 2 | Nb archives | Total Size | Read | Write | Read | Write | 
| Bundle          | bundle         | 85          | 17 GB      | x    |       | x    |x      | 
| CollisionCache  | collision      | 27          | 966 MB     | x    |       |      |       | 
| DependencyCache | dep            | 19          | 13 MB      |      |       |      |       | 
| ShaderCache     | furshader      | 4           | 2036 kB    |      |       |      |       | 
| ShaderCache     | shader         | 19          | 113 MB     |      |       |      |       | 
| ShaderCache     | staticshader   | 8           | 1767 kB    |      |       |      |       | 
| SoundCache      | sounds         | 2           | 1669 MB    | x    |x      |      |       | 
| SoundCache      | soudspc        | 9           | 2941 MB    | x    |x      |      |       | 
| StreamingCache  | streaming      | 2           | 7736 MB    |      |       |      |       | 
| TextureCache    | texture        | 32          | 9370 MB    | x    |       |      |       | 
| MetadataStore   | metadatastore  | 22          | 57 MB      | x    |       |      |       | 
| Speech          | language       | 146         | 9449 MB    | x    |x      |      |       | 
| Strings         | w3strings      | 500         | 246 MB     | x    |x      |      |       | 

Related issues :
- cache https://github.com/Traderain/Wolven-kit/issues/30
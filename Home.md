# WinReg.jl notes

- [Registry API docs](https://msdn.microsoft.com/en-us/library/windows/desktop/ms724871(v=vs.85).aspx)

## Packages in other languages

- C#/.NET
  - [`GetValue`/`SetValue`](https://msdn.microsoft.com/en-us/library/microsoft.win32.registry(v=vs.110).aspx)
  - [`RegistryKey` class](https://msdn.microsoft.com/en-us/library/microsoft.win32.registrykey(v=vs.110).aspx) ([source](https://github.com/dotnet/coreclr/blob/master/src/mscorlib/src/Microsoft/Win32/RegistryKey.cs))

- [Python](https://docs.python.org/3/library/winreg.html)
- [Ruby Win32/Registry](http://ruby-doc.org/stdlib-1.9.2/libdoc/dl/rdoc/Win32/Registry.html)
- [Perl TieRegistry](http://search.cpan.org/~adamk/Win32-TieRegistry-0.26/lib/Win32/TieRegistry.pm)
- [Perl Registry](http://search.cpan.org/~jdb/Win32-Registry-0.12/Registry.pm) (deprecated)
- [Go](https://godoc.org/golang.org/x/sys/windows/registry)
- [Rust](https://gentoo90.github.io/winreg-rs/v0.4.0/winreg/)

## Proposal

Based on the C# model, provide 2 different interfaces:

### Simple interface
- `WinReg.getvalue(keypath::AbstractString, name::AbstractString)`: queries the key/name, throws an error if it doesn't exist.
- `WinReg.getvalue(keypath::AbstractString, name::AbstractString, default)`: queries the key/name, returns `default` if it doesn't exist
- `WinReg.setvalue!(keypath, name, value)`: sets value at key, creating it if it doesn't exist

## `RegKey` interface

Uses `RegKey <: Associative{String, Any}` objects

- `WinReg.openkey(keypath::AbstractString; permissions=..., create=true)`: returns a `RegKey` object, using `permissions`, `create` determines whether to create it if it doesn't exist.
- `WinReg.openkey(regkey::RegKey, subkey::AbstractString)`: opens a subkey of `key`.
- `WinReg.deletesubkey!(regkey::RegKey, subkey::AbstractString)`
- `WinReg.iskey(keypath)` check if `key` exists

For a given `regkey::RegKey`:
- `regkey[name]`: queries key/value
- `get(regkey, name, default)`
- `keys(regkey)` gives a `KeyIterator{RegKey}`, similar to `EnvHash`.
  - `name in keys(regkey)` if `value` with `name` is defined.


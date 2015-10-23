# How to use?
First, keep in mind that this project is a library to be referenced in applications using the .NET Framework. If you will NOT use the .NET Framework, this project is not for you! To use there is no mystery, it's all very simple and easy to use. See this step-by-step:

1. Download project
2. Add to project (or create a project)
3. Compile
4. Add a reference to the project you want to use
5. In your class, add a line `using Criptografia;`
6. Create an instance of the class CryptService `CryptService crip = new CryptService(CryptProvider.DES);`
7. In the parameter you can use any of the enumerators in [CryptProvider](https://github.com/vinicius-stutz/csharp.encryption/wiki/Encryption-Types-Supported) 
8. Create a "key" like `crip.Key = "ANY_KEY_HERE";` (It can be any string)
8. To encrypt a string do `crip.Criptografar("Your message");`
9. Or, to remove encryption, do `crip.Descriptografar("Your encrypted message");`

Remember, you can refactor methods and classes, translating everything for your favorite language. Use Google Translate just as I used to write this wiki :P

Sorry because of my bad English.

Enjoy!
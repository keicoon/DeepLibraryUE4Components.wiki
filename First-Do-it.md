### Step 1  
> Open *.uproject file And type module info.
```
{
	"Name": "DeepLibrary",
	"Type": "Runtime",
	"LoadingPhase": "Default"
}		
```

### Step 2  
> Install Plugin.
```
cd ./Plugins
git clone https://github.com/keicoon/DeepLibraryUE4Components.git DeepLibrary
cd ./DeepLibrary
./setup.bat
```

### Step 3  
> Call DeepFunctionLibraary's Function.  
> Check Sample in `Test~` Functions.
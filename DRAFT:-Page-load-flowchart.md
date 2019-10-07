```mermaid
graph TD;


HTTPRequest --Apache--> CRMRootDirectory{Does Requested Path Exist}

CRMRootDirectory --yes--> PageExists{LoadPage}
CRMRootDirectory --no--> index{Look for prettyurl or redirect to Menu} 
index --> PageExists{Is Page root dir, v2, or API?}
PageExists --root--> PageExistsRoot
PageExists --v2--> PageIsV2
PageExists --api--> PageIsAPI

PageExistsRoot --> config1
PageIsV2 --> v2index(v2/index.php)
v2index --> config1(read settings from Config.php)
PageIsAPI --> apiconfig1

subgraph initPage 
    config1(read settings from Config.php) --> config2(initialize bootstrapper in LoadConfigs.php)
    config2 --> functions(Load Global Functions)
    subgraph peroot2
        functions --> peroot2AuthenticationManager(Ensure Session - See AuthenticationManager)
        peroot2AuthenticationManager --> LoadGlobals(LoadGlobalFunctions)
      end 
  end

subgraph initApi
    apiconfig1(read settings from Config.php) --> apiconfig2(initialize bootstrapper in LoadConfigs.php)
    apiconfig2 --> apiSlim(Start Slim API app)
  end


LoadGlobals --root--> render(Render Page)
LoadGlobals --v2--> renderslim(Load Slim App / Routes)

AuthenticationManager --> Apache

```
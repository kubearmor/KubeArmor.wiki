# Tech Spec

This is how the flow of code will looke like 


![image](https://user-images.githubusercontent.com/55346934/236706366-79176b4f-24fd-44cc-90d1-6e6dde85fcee.png)
a
## Getting the data (Query) 

Right now the program will use the k8s api twice 

#### 1) to get all the roles 

#### 2) to get the role bindings 

#### 3) the role binding will be associated with either 

- Service account
- User 
- Group 

user and groups are managed by platform which can be accessed by kubernetes authentication system
how to get the user/ group name is yet to be figured out 

![image](https://user-images.githubusercontent.com/55346934/236707911-868aa309-b59c-4477-aa9e-de22317678eb.png)

### how does the authentication server know what Kubernetes groups a user is a part of?

![image](https://github.com/kubearmor/KubeArmor/assets/55346934/0c1d606d-c112-4187-8e07-dc0cab3ee151)

AWS MAPPING to 

![image](https://github.com/kubearmor/KubeArmor/assets/55346934/8f7cfd2b-2586-4e03-8668-4b6e34c27ade)

AZURE

![image](https://github.com/kubearmor/KubeArmor/assets/55346934/ca9222e1-29b7-412f-b88d-a14d6df64fd5)


## Example of Struct 

```
type PermissionTable struct {
    Name      string `json:"name"`
    Kind      string `json:"kind"`
    Namespace string `json:"namespace,omitempty"`
    RoleBindingInfo        []RoleBindingInfo     `json:"RoleBindingInfo"`

}

type RoleBindingInfo struct {
    Namespace       string            `json:"namespace"`
    RoleBindingName string            `json:"role_binding_name"`
	  Name            string       `json:"rolename"`
    Rules           []RoleRuleInfo    `json:"rules"`
}

type RoleRuleInfo struct {
    APIGroups []string `json:"api_groups"`
    Resources []string `json:"resources"`
    Verbs     []string `json:"verbs"`
}

```

## Example of json 

```

[
  {
    "name": "something",
    "kind": "group",
    "namespace": "namespace",
    "RoleBindingInfo": [
      {
        "namespace": "namespace",
        "role_binding_name": "app-dev",
        "role_name" : "Dev-Team"
        "rules": [
          {
            "api_groups": [
              "kubearmor.io"
            ],
            "resources": [
              "kubearmorsecuritypolicy",
              "kubearmorhostpolicy"
            ],
            "verbs": [
              "list",
              "update",
              "add",
              "delete"
            ]
          },
          {
            "api_groups": [
              "cilium.io"
            ],
            "resources": [
              "ciliumsecuritypolicy",
              "ciliumhostpolicy"
            ],
            "verbs": [
              "get",
              "list",
              "add",
              "delete"
            ]
          }
        ]
      }
    ]
  }
]
```
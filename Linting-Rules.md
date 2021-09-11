# Linting Rules

**Note**: None of these have been implemented and are open for discussion on Discord.

## Rules

Rules are broken down into sections and defined by name. 

Currently they are all disabled by default you can only enable them in your local configuration file.

For example: To enable 'keywords', you need to edit your bls.config and add the following:
```
{
  "linter":{
    "keywords":1
  {
}
```
## Grammar Rules

**RULE** | **OPTIONS** | **STATE** | **DESCRIPTION**
-------- | ----------- | --------- | ---------------
keywords | 0 = OFF<br> 1 = CamelCase (Default)<br> 2 = Titlecase | [ ] |
endblocks | 0 = OFF (Default)<br> 1 = With Space<br> 2 = Without Space | [ ] | 

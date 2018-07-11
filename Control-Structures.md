Control structures in templates behave pretty much like in normal Lua, but here are some additions.
To use a "templateified" control structure put the keyword right after `{{`:

```
Normal if:
{{
if foo == "bar" then
	echo("Foo is bar!")
end
}}

Templateified if:
{{if foo == "bar"}}
Foo is bar!
{{end}}

{{  if  foo  ==  "bar"  }}
Extra spaces are fine.
{{  end  }}
```


### for / fori
Several versions of a simplified `for` statement:

```markdown
{{for 3}}
- Loop forwards: {{i}}
{{end}}

{{for -3}}
- Loop backwards: {{i}}
{{end}}

{{fori dog in data.dogs}}
- {{i}}: {{dog.name}}
{{end}}

{{fori data.dogs}}
- {{i}}: {{it.name}}
{{end}}
```


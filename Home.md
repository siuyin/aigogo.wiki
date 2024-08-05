# Overview

## Front-end

[func main()](https://github.com/siuyin/aigogo/blob/db1c85ef9c8d3e881d69f8ec48a50c74582d40ca/cmd/aigogo/main.go#L78C1-L96C1)
```
func main() {
	defer cl.Close()


	depl := dflt.EnvString("DEPLOY", "DEV")
	if depl == "DEV" {
		tmpl = template.Must(template.ParseGlob("./internal/public/*.html"))
		http.Handle("/", http.FileServer(http.Dir("./internal/public"))) // DEV
	} else {
		tmpl = template.Must(template.ParseFS(public.Content, "*.html"))
		http.Handle("/", http.FileServer(http.FS(public.Content))) // PROD
	}


	indexFunc := func(w http.ResponseWriter, r *http.Request) {
		if err := tmpl.ExecuteTemplate(w, "main.html", tmplDat{Body: "main", JS: "/main.js"}); err != nil {
			io.WriteString(w, err.Error())
		}
	}
	http.HandleFunc("/{$}", indexFunc)


```
## Back-end

# Build
Build command:
```
skaffold build
```
[skaffold.yaml](https://github.com/siuyin/aigogo/blob/main/skaffold.yaml)
```
apiVersion: skaffold/v4beta8
kind: Config


build:
  artifacts:
  - image: siuyin/aigogo
  local:
    push: true
```

[Dockerfile](https://github.com/siuyin/aigogo/blob/main/Dockerfile)

# Deploy
Cloud Run:

Enter secrets and variables in to environment variables:
* API_KEY : your secret API_KEY
* MAPS_API_KEY : your secret API KEY
* DEPLOY : PROD


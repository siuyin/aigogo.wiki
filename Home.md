# Software Overview
**Important: The links in this wiki lead to a snapshot of the software.** To view the latest version, select the main branch after following the link.

## Global variables and init

[globs](https://github.com/siuyin/aigogo/blob/db1c85ef9c8d3e881d69f8ec48a50c74582d40ca/cmd/aigogo/main.go#L33C1-L44C2)
```
var (
	cl *client.Info // LLM client


	emCl       *client.Info // embedding client
	em         *genai.EmbeddingModel
	collection *chromem.Collection
	db         *chromem.DB


	mapsClient *maps.Client


	tmpl *template.Template
)
```

[init](https://github.com/siuyin/aigogo/blob/db1c85ef9c8d3e881d69f8ec48a50c74582d40ca/cmd/aigogo/main.go#L59C1-L76C2)
```
func init() {
	if os.Getenv("API_KEY") == "" || os.Getenv("MAPS_API_KEY") == "" { // we are in testing mode
		return
	}
	cl = client.New()
	cl.Model.SafetySettings = []*genai.SafetySetting{
		{Category: genai.HarmCategoryDangerousContent, Threshold: genai.HarmBlockOnlyHigh},
		// {Category: genai.HarmCategoryMedical,Threshold: genai.HarmBlockMediumAndAbove},
	}
	temp := float32(0.0)
	cl.Model.GenerationConfig.Temperature = &temp
	em = initEmbeddingClient()
	collection = initDB()
	mapsClient = initMapsClient()
	initAigogoDataPath()


	log.Println("application initialised")
}
```

## main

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

[main template](https://github.com/siuyin/aigogo/blob/db1c85ef9c8d3e881d69f8ec48a50c74582d40ca/cmd/aigogo/internal/public/main.html#L1C1-L16C8)
```
<!DOCTYPE html>
<html lang="en">


<head>
    {{template "header.html"}}
</head>


<body>
    {{if eq .Body "main"}} {{template "mainbody.html" .JS}}
    {{else if eq .Body "personallog"}} {{template "personallogbody.html" .JS}}
    {{else if eq .Body "memories"}} {{template "memoriesbody.html" .JS}}
    {{end}}
    {{template "footer.html"}}
</body>


</html>
```

[mainbody.html fragment](https://github.com/siuyin/aigogo/blob/db1c85ef9c8d3e881d69f8ec48a50c74582d40ca/cmd/aigogo/internal/public/mainbody.html#L1C1-L19C44)
```
<h1>AiGoGo</h1>
<p>Hello, your fun friend AiGoGo here.
    <span id="geoCoords"></span>.
    <span id="currentTime"></span>.
    How can I help?
</p>
<div>
    <button id="personalLog" class="green">Personal Log</button>
    <button id="activities">Activities</button>
</div>
<div id="activitiesScreen">
    <p>Suggestions:
        <select name="suggestions" id="selected-suggestion">
            <option value="" disabled selected hidden>Click here for suggested activities</option>
            <!-- <option value="personal-log">Personal Log</option> -->
            <optgroup label="infotainment">
                <option
                    value="Please suggest a tongue twister or limmerick picked at random for me to practice my articulation skills.">
                    Tongue Twists</option>"
```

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

[Dockerfile](https://github.com/siuyin/aigogo/blob/db1c85ef9c8d3e881d69f8ec48a50c74582d40ca/Dockerfile#L1C1-L9C17)
```
FROM golang:1.22.1 AS build
WORKDIR /src
COPY . /src/
RUN  cd cmd/aigogo; CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -v -o /bin/app main.go


FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /bin/app /bin/app
EXPOSE 8080
CMD ["/bin/app"]
```

# Deploy
Cloud Run:

Enter secrets and variables in to environment variables:
* API_KEY : your secret API_KEY
* MAPS_API_KEY : your secret API KEY
* DEPLOY : PROD


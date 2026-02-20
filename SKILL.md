---
name: torus-openapi
description: "Write and maintain torus-openapi specs — an RSpec extension that compiles OpenAPI 3.0 specs from test cases. Use when creating operation specs, debugging schema inference, running spec compilation, or managing drift detection."
---

# torus-openapi

Write RSpec tests that produce OpenAPI 3.0 specs. Tests are the source of truth.

## When to Use

Use this skill when the user wants to:

- Write or modify RSpec specs for API operations
- Compile an OpenAPI spec from tests (`COMPILE_OPENAPI=1`)
- Debug drift detection, schema inference, or path inference issues
- Set up `spec_helper.rb` for torus-openapi integration
- Understand how test metadata maps to OpenAPI fields

## Architecture

```
RSpec test runs
  ↓  Recorder middleware captures request/response as Record objects
PathInferer resolves concrete paths → templates
  ↓
Compiler (Records → OpenAPI 3.0 hash)
  ↓
Writer (→ openapi.yml / openapi.json)
```

- **Compile mode:** `COMPILE_OPENAPI=1 OPENAPI_YAML_OUTPUT_FILE=openapi.yml bundle exec rspec`
- **Normal mode:** drift detection only — compiles in-memory, diffs against on-disk spec, warns on divergence

## Setup — spec_helper.rb

```ruby
require "torus_openapi/rspec"

TorusOpenAPI.configure do |c|
  c.title     = "My API"
  c.version   = "1.0.0"
  c.spec_path = "openapi.yml"   # existing spec for drift detection
end

RSpec.configure do |config|
  config.include Rack::Test::Methods
end
```

`app` is provided automatically by the RSpec integration — it wraps `described_class` in the `Recorder`.

## Writing an Operation Spec — Checklist

Follow this order every time:

1. Create spec file in `spec/operations/` using snake\_case naming
2. Set `described_class` to the Operation class
3. Add `summary:` and `tags:` metadata on the `describe` block
4. Add `path:` if the endpoint has path parameters (**recommended** — don't rely on inference for single examples)
5. Write `it` blocks exercising the endpoint via `get`/`post`/`put`/`patch`/`delete`
6. Ensure response bodies are JSON for schema inference
7. Run `COMPILE_OPENAPI=1 OPENAPI_YAML_OUTPUT_FILE=openapi.yml bundle exec rspec` to regenerate

## Spec Patterns

### GET — no params

```ruby
RSpec.describe Operations::ListPets, summary: "List all pets", tags: ["pets"] do
  it "returns all pets" do
    get "/pets"
    expect(last_response.status).to eq(200)
  end
end
```

**Produces:**
```yaml
/pets:
  get:
    operationId: listPets
    summary: List all pets
    tags: [pets]
    responses:
      "200":
        description: OK
        content:
          application/json:
            schema: { ... inferred ... }
```

### GET — with path params

```ruby
RSpec.describe Operations::ShowPet,
  summary: "Show a specific pet",
  path: "/pets/{petId}",
  tags: ["pets"] do

  it "returns the pet" do
    get "/pets/42"
    expect(last_response.status).to eq(200)
    body = JSON.parse(last_response.body)
    expect(body["id"]).to eq("42")
  end
end
```

**Key:** `path: "/pets/{petId}"` tells the Recorder which segments are parameters. It extracts `{ "petId" => "42" }` and injects them as query params for the Operation to read via `params["petId"]`.

### POST — with request body

```ruby
RSpec.describe Operations::CreatePet, summary: "Create a pet", tags: ["pets"] do
  it "creates a pet" do
    post "/pets", '{"name":"Rex","breed":"pug"}', { "CONTENT_TYPE" => "application/json" }
    expect(last_response.status).to eq(200)
  end
end
```

### Multiple examples → richer schemas

Multiple `it` blocks for the same operation are merged:
- **Properties:** unioned (all observed keys appear)
- **Required:** intersected (only keys present in *every* observation)

```ruby
RSpec.describe Operations::ShowPet, path: "/pets/{petId}", summary: "Show a pet" do
  it "returns a cat" do
    get "/pets/1"   # body: { id: "1", name: "Whiskers", indoor: true }
  end

  it "returns a dog" do
    get "/pets/2"   # body: { id: "2", name: "Rex" }
    # 'indoor' absent → not required, but still in properties
  end
end
```

### Multiple status codes

```ruby
RSpec.describe Operations::ShowPet, path: "/pets/{petId}", summary: "Show a pet" do
  it "returns the pet" do
    get "/pets/1"
    expect(last_response.status).to eq(200)
  end

  it "returns 404 for missing pet" do
    get "/pets/999"
    expect(last_response.status).to eq(404)
  end
end
```

Produces both `"200"` and `"404"` response entries.

## RSpec Metadata Reference

Set on the `describe` block. All optional except `described_class`.

| Key | Type | Default | Purpose |
|---|---|---|---|
| `summary:` | `String` | none | OpenAPI `summary` |
| `path:` | `String` | concrete request path | Path template, e.g. `"/pets/{petId}"`. Required for path-param extraction. |
| `tags:` | `Array<String>` | none | OpenAPI `tags` |
| `description:` | `String` | none | OpenAPI `description` (longer text) |
| `operation_id:` | `String` | inferred from class | Override auto-inferred operationId |

## operationId Inference

Derived from `described_class.name`, stripping up to the last `::Operations::`, then lowerCamelCasing:

| Class name | operationId |
|---|---|
| `Operations::ListPets` | `listPets` |
| `Operations::ShowPet` | `showPet` |
| `MyApp::Operations::CreatePet` | `createPet` |
| `Operations::Pets::Toys::ListPetToys` | `petsToysListPetToys` |

Override with `operation_id: "myCustomId"` when the convention doesn't fit.

## Schema Inference

Schemas come from `JSON.parse`d response/request bodies:

| Ruby value | OpenAPI type |
|---|---|
| `Integer` | `integer` |
| `Float` | `number` |
| `true`/`false` | `boolean` |
| `String` | `string` |
| `nil` | `nullable: true` |
| `Hash` | `object` with `properties` and `required` |
| `Array` | `array` with `items` inferred from elements |

**Path/query params** are always strings from Rack. Digit-pattern heuristic: values matching `/\A-?\d+\z/` get `type: integer`, otherwise `type: string`.

## Path Inference (when `path:` is omitted)

If multiple `it` blocks hit the same operation with different concrete paths (e.g. `/pets/1` and `/pets/2`), PathInferer diffs the segments to discover variables. The preceding static segment is singularized to derive the param name (`pets` → `petId`).

**Single observations keep the concrete path.** For reliable results, either:
- Provide `path:` explicitly (**recommended**), or
- Ensure ≥2 examples with different path param values

## Drift Detection

Runs automatically on normal `rspec` (no `COMPILE_OPENAPI`). Compares compiled-from-tests vs on-disk spec.

**Compared** (structural): paths, methods, parameters (name/location/schema type), request body schemas, response status codes & schemas

**Ignored** (cosmetic): `summary`, `description`, `tags`, `examples`

```
[TorusOpenAPI] Spec drift detected (2):
  + POST /widgets (createWidget) — not in spec
  ~ GET /pets (listPets) — response 200 schema changed (added: breed)
  Run with COMPILE_OPENAPI=1 to update the spec.
```

## Updating an Existing Spec

When operation behavior changes:

1. Add/modify `it` blocks to cover the new behavior
2. Run `bundle exec rspec` — drift detection shows what changed
3. Review the drift output
4. Run `COMPILE_OPENAPI=1 OPENAPI_YAML_OUTPUT_FILE=openapi.yml bundle exec rspec` to update

## Framework Independence

torus-openapi has **no dependency on Plinth**. Any class responding to `.to_proc` returning `-> (env) { [status, headers, body] }` works as `described_class`. The Recorder calls `described_class.to_proc.call(env)`.

## Configuration Reference

```ruby
TorusOpenAPI.configure do |c|
  c.title       = "My API"           # info.title
  c.version     = "1.0.0"            # info.version
  c.description = "Optional"         # info.description
  c.spec_path   = "openapi.yml"      # existing spec for drift detection
  c.singularizer = ->(word) { ... }  # custom singularizer for path param names
end
```

Output targets are **ENV-driven**:
- `OPENAPI_YAML_OUTPUT_FILE` — write YAML
- `OPENAPI_JSON_OUTPUT_FILE` — write JSON

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| No spec generated | `COMPILE_OPENAPI` not set, or no output ENV var | Set both: `COMPILE_OPENAPI=1 OPENAPI_YAML_OUTPUT_FILE=openapi.yml` |
| Path params not extracted | Missing `path:` metadata | Add `path: "/things/{thingId}"` to the `describe` block |
| Schema missing properties | Response body not JSON | Ensure `content-type: application/json` and non-empty body |
| `required` too broad/narrow | Single example | Add more `it` blocks — required is intersected across observations |
| Drift warns about removed op | Test not running for that operation | Ensure the spec file has a test; drift compares compiled vs on-disk |
| operationId wrong | Class nesting doesn't match expected convention | Use `operation_id:` metadata to override |
| Path stays concrete (e.g. `/pets/1`) | Single observation without `path:` | Provide `path:` explicitly or add a second example with a different param value |

## Complete Example (Plinth + torus-openapi)

```
project/
├── config.ru
├── openapi.yml           # generated by torus-openapi
├── operations/
│   ├── ping.rb
│   ├── echo.rb
│   └── show_widget.rb
├── spec/
│   ├── spec_helper.rb
│   └── operations/
│       └── api_spec.rb   # or one file per operation
├── Gemfile
└── .rspec
```

**spec_helper.rb:**
```ruby
require "plinth"
require "rack/test"
require "json"
require "torus_openapi/rspec"

Dir[File.join(__dir__, "../operations/*.rb")].each { |f| require f }

TorusOpenAPI.configure do |c|
  c.title   = "My API"
  c.version = "1.0.0"
  c.spec_path = "openapi.yml"
end

RSpec.configure do |config|
  config.include Rack::Test::Methods
end
```

**spec/operations/api_spec.rb:**
```ruby
require "spec_helper"

RSpec.describe Plinth::Operations::Ping, summary: "Health ping" do
  it "returns pong" do
    get "/ping"
    expect(last_response.status).to eq(200)
    body = JSON.parse(last_response.body)
    expect(body["status"]).to eq("pong")
  end
end

RSpec.describe Plinth::Operations::Echo, summary: "Echo a message" do
  it "echoes the message back" do
    post "/echo", '{"message":"hello"}', { "CONTENT_TYPE" => "application/json" }
    expect(last_response.status).to eq(200)
  end
end

RSpec.describe Plinth::Operations::ShowWidget,
  summary: "Show a widget",
  path: "/widgets/{widgetId}" do

  it "returns the widget" do
    get "/widgets/abc-123"
    expect(last_response.status).to eq(200)
  end
end
```

**Compile:** `COMPILE_OPENAPI=1 OPENAPI_YAML_OUTPUT_FILE=openapi.yml bundle exec rspec`

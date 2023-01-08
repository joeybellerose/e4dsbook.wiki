Welcome to the e4dsbook wiki!

```elixir
VegaLite.new(width: 600)
|> VegaLite.data_from_values(penguins,
  only: ["flipper_length_mm", "body_mass_g", "species"]
)
|> VegaLite.layers([
  VegaLite.new()
  |> VegaLite.mark(:point) #if you change this to default "circle" shape will not work
  |> VegaLite.encode_field(:x, "flipper_length_mm", type: :quantitative)
  |> VegaLite.encode_field(:y, "body_mass_g", type: :quantitative, scale: [type: :linear])
  |> VegaLite.encode_field(:shape, "species", type: :nominal),
  VegaLite.new()
  |> VegaLite.mark(:line)
  |> VegaLite.encode_field(:x, "flipper_length_mm", type: :quantitative)
  |> VegaLite.encode_field(:y, "body_mass_g", type: :quantitative)
  |> VegaLite.encode_field(:color, "species", type: :nominal)
  |> VegaLite.transform(loess: "body_mass_g", on: "flipper_length_mm")
])
```

![](https://user-images.githubusercontent.com/28072958/211179427-c6a892f5-997b-411b-be87-753a92809072.mp4)

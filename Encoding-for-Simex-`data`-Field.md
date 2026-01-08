## Overview
The encoder is used to encode your case class into a `Vector[Datum]` object, which then can be used to set the `data` property of Simex message. Currently, it supports the following:

- Scala primitives
- Option
- Either
- Array, List
- Case classes
- Enums

## Autogenerating Encoders
First, import the following:

`import io.github.thediscprog.simex.codec.*`

Then, when defining the case class, ensure that it `derives SimexEncoder`:
```
case class MyCase(....) derives SimexEncoder
```

Finally, to use it:
```
val encoder: SimexEncoder[MyCase] = summon[SimexEncoder[MyCase]]

val data: Vector[Datum] = encoder.encode(None, myCase)

val simexRequest = Simex(..., data = data)
```

The first argument to encode is a `Option[String]` that sets the `Datum`'s `check` property.

## Creating Encoders to Handle Specific objects
TODO


# NIEM JSON Normalization

We want JSON data to be as simple as possible, without sacrificing the ability for anyone who understands NIEM to understand the data. JSON-LD goes a long way, but there are a couple of issues:

1. We want to enable developers to omit "@context" on messages, when the message is identified as a message defined by a message specification that provides a context. This matches our expectations regarding XML and XML Schema. XML instance documents don't need to be validated against a schema at run-time. It's enough that if they _were_ tested, they would validate.
2. We want to enable the use of literal (vs. object) values in messages, for simplicity, in cases where it doesn't match the NIEM data model. But we want those literals to be able to be mapped to the objects from which they were derived.

In short, we want to support messages that look like this:

``` json
{
  "person": {
    "age": {
      "decimalValue": 42.5,
      "unit": "ANN"
    },
    "birth": {
      "date": "1978-01-01"
    }
  }
}
```

We don't want to require that messages look like this:

``` json
{
  "@context": {
    "nc": "http://release.niem.gov/niem/niem-core/5.0/#",
    "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
    "unece": "http://release.niem.gov/niem/codes/unece_rec20/5.0/#",
    "xs": "http://www.w3.org/2001/XMLSchema#"
  },
  "nc:Person": {
    "nc:PersonAgeMeasure": {
      "unece:TimeUnitCode": {
        "rdf:value": {
          "@value": "ANN",
          "@type": "xs:token"
        }
      },
      "nc:MeasureDecimalValue": {
        "rdf:value": {
          "@value": "42.5",
          "@type": "xs:decimal"
        }
      }
    },
    "nc:PersonBirthDate": {
      "nc:Date": {
        "rdf:value": {
          "@value": "1978-01-01",
          "@type": "xs:date"
        }
      }
    }
  }
}
```

But we want the second form to be able to be deterministically created to establish conformance with NIEM's JSON Specification.

We make the **plain NIEM JSON document** fully conformant to JSON-LD and the NIEM data model through a process called **NIEM JSON normalization**. This process yields a **NIEM JSON-LD document**. The resulting **NIEM JSON-LD document** is, in turn, conformant to NIEM, but is not what is sent as an actual payload. The vastly simpler **plain NIEM JSON document** is sent.

This allows developers to implement to the style of JSON that they normally use, while still maintaining a process for showing that an exchange is conceptually conformant to NIEM.

# NIEM JSON Normalization

We define *NIEM JSON normalization* which performs the following transformations

1. Apply the context to the JSON data
2. Convert literals to objects with typed values

This process enables *plain old json objects* to be converted to best-practice JSON-LD.

>Question for later: is there a simpler syntax for named graphs (to support `@structures:relationshipMetadata` that could be applied in this process? #todo 

Note: We're using the term "JSON document" analogous to "XML document", even though it's not necessarily a document. The JSON RFC ([RFC 8259](https://tools.ietf.org/html/rfc8259)) uses the term "JSON text", which is awkward. The JSON Schema specification uses "JSON document".

# Step 1: Apply the context to the JSON data

We expect a JSON-LD context to be a part of a message specification for a JSON exchange. We don't want to add JSON-LD contexts inline to runtime data. We also don't really want to clutter up JSON data with `@context` properties.

This step applies the context from the message specification to an instance.

# Step 2: Convert literals to objects

In the NIEM JSON Specification v4.0, we specified literal-to-object conversion.

This step extends that process by providing for explicit typing, applying RDF-friendly XML Schema data types.

# A simple example

Take this XML data:

```
<?xml version="1.0" encoding="US-ASCII"?>
<nc:PersonBirthDate xmlns:nc="http://release.niem.gov/niem/niem-core/5.0/">
  <nc:Date>1978-01-01</nc:Date>
</nc:PersonBirthDate>
```

As an example, this Plain NIEM JSON represents the same data:

``` json
{
  "birth": {
    "date": "1978-01-01"
  }
}
```

This context is provided for the plain JSON:

``` json
{
  "nc": "http://release.niem.gov/niem/niem-core/5.0/#",
  "birth": "nc:PersonBirthDate",
  "date": "nc:Date"
}
```

After step 1, with the context applied (and using a context defining namespaces for readability), the result is:

``` json
{
  "@context": {
    "nc": "http://release.niem.gov/niem/niem-core/5.0/#"
  },
  "nc:PersonBirthDate": {
    "nc:Date": "1978-01-01"
  }
}
```

Step 2, literal-to-object conversion, consists of:

- Iterate over each property that has a literal value, where the property's definition in NIEM requires an object value
- Identify the nearest base type that appears within the list of **RDF-compatible XSD types** provided by [RDF Concepts Section 5.1, The XML Schema Built-in Datatypes](https://www.w3.org/TR/2014/REC-rdf11-concepts-20140225/#xsd-datatypes)
- Replace the literal value of the property with an object that follows the template, where:
    - `$literal-value` is the literal value
    - `$type` is the nearest base type on the list
    
    ``` json
    {
      "rdf:value": {
        "@value": "$literal-value",
        "@type": "$type"
      }
    }
    ```
- Add newly required namespaces to the context

Property `nc:Date` is defined by the NIEM data model to be an object type, with a simple value of type `xs:date`, which is on the list of RDF-compatible XSD types. Adding `rdf:value` requires adding the `rdf` namespaces to the context. Specifying `xs:date` as the type requires adding the `xs` namespace to the context. Converting `nc:Date` to an object then yields:

```
{
  "@context": {
    "nc": "http://release.niem.gov/niem/niem-core/5.0/#",
    "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
    "xs": "http://www.w3.org/2001/XMLSchema#"
  },
  "nc:PersonBirthDate": {
    "nc:Date": {
      "rdf:value": {
        "@value": "1978-01-01",
        "@type": "xs:date"
      }
    }
  }
}
```

## Example 2, more complex

Take the following XML example:

```xml
<?xml version="1.0" encoding="US-ASCII"?>
<nc:Person xmlns:nc="http://release.niem.gov/niem/niem-core/5.0/"
           xmlns:unece="http://release.niem.gov/niem/codes/unece_rec20/5.0/">
  <nc:PersonAgeMeasure>
    <nc:MeasureDecimalValue>42.5</nc:MeasureDecimalValue>
    <unece:TimeUnitCode>ANN</unece:TimeUnitCode>
  </nc:PersonAgeMeasure>
  <nc:PersonBirthDate>
    <nc:Date>1978-01-01</nc:Date>
  </nc:PersonBirthDate>
</nc:Person>
```

We'd like to enable a very simple JSON representation, utilizing properties preferred by the developers of the message specification:

```json
{
  "person": {
    "age": {
      "decimalValue": 42.5,
      "unit": "ANN"
    },
    "birth": {
      "date": "1978-01-01"
    }
  }
}
```

This can be facilitated with a context by creating namespace aliases for `nc` and `unece` while using aliases to map the short simple JSON names to the applicable NIEM property names:

``` json
{
  "nc": "http://release.niem.gov/niem/niem-core/5.0/#",
  "unece": "http://release.niem.gov/niem/codes/unece_rec20/5.0/#",
  "person": "nc:Person",
  "age": "nc:PersonAgeMeasure",
  "decimalValue": "nc:MeasureDecimalValue",
  "unit": "unece:TimeUnitCode",
  "birth": "nc:PersonBirthDate",
  "date": "nc:Date"
}
```

JSON-LD compaction yields the following JSON-LD instance. For maximum readability, we here use a context that only has aliases for namespaces. Remember that the full context does _not_ need to be included in each message sent.  [playground link](https://json-ld.org/playground/#startTab=tab-compacted&json-ld=%7B%22%40context%22%3A%7B%22nc%22%3A%22http%3A%2F%2Frelease.niem.gov%2Fniem%2Fniem-core%2F5.0%2F%23%22%2C%22unece%22%3A%22http%3A%2F%2Frelease.niem.gov%2Fniem%2Fcodes%2Funece_rec20%2F5.0%2F%23%22%2C%22person%22%3A%22nc%3APerson%22%2C%22age%22%3A%22nc%3APersonAgeMeasure%22%2C%22decimalValue%22%3A%22nc%3AMeasureDecimalValue%22%2C%22unit%22%3A%22unece%3ATimeUnitCode%22%2C%22birth%22%3A%22nc%3APersonBirthDate%22%2C%22date%22%3A%22nc%3ADate%22%7D%2C%22person%22%3A%7B%22age%22%3A%7B%22decimalValue%22%3A42.5%2C%22unit%22%3A%22ANN%22%7D%2C%22birth%22%3A%7B%22date%22%3A%221978-01-01%22%7D%7D%7D&context=%7B%22nc%22%3A%22http%3A%2F%2Frelease.niem.gov%2Fniem%2Fniem-core%2F5.0%2F%23%22%2C%22unece%22%3A%22http%3A%2F%2Frelease.niem.gov%2Fniem%2Fcodes%2Funece_rec20%2F5.0%2F%23%22%7D)

```json
{
  "@context": {
    "nc": "http://release.niem.gov/niem/niem-core/5.0/#",
    "unece": "http://release.niem.gov/niem/codes/unece_rec20/5.0/#"
  },
  "nc:Person": {
    "nc:PersonAgeMeasure": {
      "unece:TimeUnitCode": "ANN",
      "nc:MeasureDecimalValue": 42.5
    },
    "nc:PersonBirthDate": {
      "nc:Date": "1978-01-01"
    }
  }
}
```

Within this instance, there are 3 places where the values are literals, but the NIEM data model says they should be objects:

- `unece:TimeUnitCode`, which has a string literal, but should have an object with a value based on `xs:token`.
- `nc:MeasureDecimalValue`, which has a number literal, but should have an object with a value based on `xs:decimal`. Note that JSON-LD by default will type a non-integer number literal as `xs:double`.
- `nc:Date`, which has a string literal, but should have an object with a value of type `xs:date`.

Step 2: literal-to-object conversion

This stage converts literal values to objects holding properly-typed literal values. Each step includes examples from above.

- Iterate over each property that has a literal value, where the property's definition requires an object value
    - In the above example, `unece:TimeUnitCode`, `nc:MeasureDecimalValue`, and `nc:Date` have literal values that should be objects.
- On each property, identify the expected simple type of the simple content of the property according to the NIEM data model.
    - `unece:TimeUnitCode` has type `unece:TimeCodeType`, which has simple content of type `unece:TimeCodeSimpleType`.
    - `nc:MeasureDecimalValue` has type `niem-xs:decimal`, which has simple content of type `xs:decimal`.
    - `nc:Date` has type `niem-xs:date`, which has simple content of type `xs:date`.
- Identify the nearest base type that appears within the list provided by [RDF Concepts Section 5.1, The XML Schema Built-in Datatypes](https://www.w3.org/TR/2014/REC-rdf11-concepts-20140225/#xsd-datatypes)
    - `unece:TimeCodeSimpleType` restricts `xs:token`, which is on the list.
    - `xs:decimal` is on the list.
    - `xs:date` is on the list.
- Replace the literal value of the property with an object that follows the template, where:
    - `$literal-value` is the literal value
    - `$type` is the nearest base type on the list

    ```
    {
      "rdf:value": {
        "@value": "$literal-value",
        "@type": "$type"
      }
    }
    ```
    
    - For example, replace `"unece:TimeCode": "ANN"` with:

        ```
        "unece:TimeCode: { 
          "rdf:value": { 
            "@value": "ANN", 
            "@type": "xs:token"
          }
        }
        ```
        
        The remaining properties appear in the full instance below.

```
{
  "@context": {
    "nc": "http://release.niem.gov/niem/niem-core/5.0/#",
    "unece": "http://release.niem.gov/niem/codes/unece_rec20/5.0/#",
    "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
    "xs": "http://www.w3.org/2001/XMLSchema#"
  },
  "nc:Person": {
    "nc:PersonAgeMeasure": {
      "unece:TimeUnitCode": {
        "rdf:value": {
          "@value": "ANN",
          "@type": "xs:token"
        }
      },
      "nc:MeasureDecimalValue": {
        "rdf:value": {
          "@value": "42.5",
          "@type": "xs:decimal"
        }
      }
    },
    "nc:PersonBirthDate": {
      "nc:Date": {
        "rdf:value": {
          "@value": "1978-01-01",
          "@type": "xs:date"
        }
      }
    }
  }
}
```

## Example 2, broken down into discrete steps

1. Iterate over each property that has a literal value, where the property's definition requires an object value.
2. On each property, identify the expected simple type of the simple content of the property according to the NIEM data model.
3. Identify the nearest base type that appears within the list provided by [RDF Concepts Section 5.1, The XML Schema Built-in Datatypes](https://www.w3.org/TR/2014/REC-rdf11-concepts-20140225/#xsd-datatypes)
4. Replace the literal value of the property with an object that follows the template, where:
	- `$literal-value` is the literal value
	- `$type` is the nearest base type on the list

Let's look at each of the applicable properties from the example:

### `unit`
1. `unit` has a literal value, but is mapped to NIEM's `unece:TimeUnitCode`, which is an object.
2. `unece:TimeUnitCode` has type `unece:TimeCodeType`, which has simple content of type `unece:TimeCodeSimpleType`.
3. `unece:TimeCodeSimpleType` restricts `xs:token`, which is on the list.
4. Replace the literal value `unit` with an object following the above template, leaving us with this JSON-LD object:

```json
 "unece:TimeUnitCode": {
 	"rdf:value": {
		"@value": "ANN",
		"@type": "xs:token"
	}
}
```

### `decimalValue`

1. `decimalValue` has a literal value, but is mapped to NIEM's `nc:MeasureDecimalValue`, which is an object.
2. `nc:MeasureDecimalValue` has type `niem-xs:decimal`, which has simple content of type `xs:decimal`.
3. `xs:decimal` is on the list.
4. Replace the literal value `decimalValue` with an object following the above template, leaving us with this JSON-LD object:

```json
"nc:MeasureDecimalValue": {
	"rdf:value": {
		"@value": "42.5",
		"@type": "xs:decimal"
	}
}
```


### `date`

1. `date` has a literal value, but is mapped to NIEM's `nc:Date`, which is an object.
2. `nc:Date` has type `niem-xs:date`, which has simple content of type `xs:date`.
3. `xs:date` is on the list.
4. Replace the literal value `date` with an object following the above template, leaving us with this JSON-LD object:

```json
"nc:Date": {
	"rdf:value": {
		"@value": "1978-01-01",
		"@type": "xs:date"
	}
}
```

## Normalization Process Diagram

### Left-to-Right

- [Left-to-Right Normalization (SVG)](images/json_normalization_ext_context_compact.svg)
- [Left-to-Right Normalization (PNG)](images/json_normalization_ext_context_compact.png)

[[images/json_normalization_ext_context_compact.svg]]

### Top-Down

- [Top-Down Normalization (SVG)](images/json_normalization_ext_context_td_compact_alternating.svg)
- [Top-Down Normalization (PNG)](images/json_normalization_ext_context_td_compact_alternating.png)

[[images/json_normalization_ext_context_td_compact_alternating.svg]]

- [Top-Down Normalization (SVG)](images/json_normalization_ext_context_td_compact_alternating2.svg)
- [Top-Down Normalization (PNG)](images/json_normalization_ext_context_td_compact_alternating2.png)

[[images/json_normalization_ext_context_td_compact_alternating2.svg]]

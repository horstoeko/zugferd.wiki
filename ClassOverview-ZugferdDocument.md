# horstoeko\zugferd\ZugferdDocument

Class representing the document basics

## Methods

### getProfileId

#### Summary

Returns the selected profile id

#### Signature

```php
public function getProfileId(): int
{
}

```

### getProfileDefinition

#### Summary

Returns the profile definition

#### Signature

```php
public function getProfileDefinition(): array
{
}

```

### getProfileDefinitionParameter

#### Summary

Get a parameter from profile definition

#### Signature

```php
public function getProfileDefinitionParameter(string $parameterName): mixed
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| parameterName | string | :x: |

### deserialize

#### Summary

Deserialize XML content to internal invoice object

#### Signature

```php
public function deserialize(mixed $xmlContent): \horstoeko\zugferd\entities\basic\rsm\CrossIndustryInvoice|\horstoeko\zugferd\entities\basicwl\rsm\CrossIndustryInvoice|\horstoeko\zugferd\entities\en16931\rsm\CrossIndustryInvoice|\horstoeko\zugferd\entities\extended\rsm\CrossIndustryInvoice|\horstoeko\zugferd\entities\minimum\rsm\CrossIndustryInvoice
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| xmlContent | mixed | :x: |

### serializeAsXml

#### Summary

Serialize internal invoice object as XML

#### Signature

```php
public function serializeAsXml(): string
{
}

```

### serializeAsJson

#### Summary

Serialize internal invoice object as JSON

#### Signature

```php
public function serializeAsJson(): string
{
}

```

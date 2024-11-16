# horstoeko\zugferd\ZugferdDocument

Class representing the document basics

## Methods

### getProfileId

```php
public function getProfileId(): int
{
}

```
Returns the selected profile id


### getProfileDefinition

```php
public function getProfileDefinition(): array
{
}

```
Returns the profile definition


### getProfileDefinitionParameter

```php
public function getProfileDefinitionParameter(string $parameterName): mixed
{
}

```
Get a parameter from profile definition

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| parameterName | string | :x: |

### deserialize

```php
public function deserialize(mixed $xmlContent): \horstoeko\zugferd\entities\basic\rsm\CrossIndustryInvoice|\horstoeko\zugferd\entities\basicwl\rsm\CrossIndustryInvoice|\horstoeko\zugferd\entities\en16931\rsm\CrossIndustryInvoice|\horstoeko\zugferd\entities\extended\rsm\CrossIndustryInvoice|\horstoeko\zugferd\entities\minimum\rsm\CrossIndustryInvoice
{
}

```
Deserialize XML content to internal invoice object

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| xmlContent | mixed | :x: |

### serializeAsXml

```php
public function serializeAsXml(): string
{
}

```
Serialize internal invoice object as XML


### serializeAsJson

```php
public function serializeAsJson(): string
{
}

```
Serialize internal invoice object as JSON


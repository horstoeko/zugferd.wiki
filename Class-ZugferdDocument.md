# horstoeko\zugferd\ZugferdDocument

Class representing the document basics

## Methods

### getProfileId

#### Summary

_Returns the selected profile id_

#### Signature

```php
public function getProfileId(): int;

```

### getProfileDefinition

#### Summary

_Returns the profile definition_

#### Signature

```php
public function getProfileDefinition(): array;

```

### getProfileDefinitionParameter

#### Summary

_Get a parameter from profile definition_

#### Signature

```php
public function getProfileDefinitionParameter(string $parameterName): mixed;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| parameterName | string | :x: |

### deserialize

#### Summary

_Deserialize XML content to internal invoice object_

#### Signature

```php
public function deserialize(mixed $xmlContent): \horstoeko\zugferd\entities\basic\rsm\CrossIndustryInvoice|\horstoeko\zugferd\entities\basicwl\rsm\CrossIndustryInvoice|\horstoeko\zugferd\entities\en16931\rsm\CrossIndustryInvoice|\horstoeko\zugferd\entities\extended\rsm\CrossIndustryInvoice|\horstoeko\zugferd\entities\minimum\rsm\CrossIndustryInvoice;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| xmlContent | mixed | :x: |

### serializeAsXml

#### Summary

_Serialize internal invoice object as XML_

#### Signature

```php
public function serializeAsXml(): string;

```

### serializeAsJson

#### Summary

_Serialize internal invoice object as JSON_

#### Signature

```php
public function serializeAsJson(): string;

```

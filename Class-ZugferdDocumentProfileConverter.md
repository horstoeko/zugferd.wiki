## Summary

Class representing a converter to change a document's profile to another profile

## Methods

### convertFromFileToFile <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Convert from file to file_

#### Signature

```php
public static function convertFromFileToFile(string $fromFilename, string $toFile, int $newProfileId): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| fromFilename | string | :x: |
| toFile | string | :x: |
| newProfileId | int | :x: |

### convertFromFileToString <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Convert from file to string_

#### Signature

```php
public static function convertFromFileToString(string $fromFilename, int $newProfileId): string
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| fromFilename | string | :x: |
| newProfileId | int | :x: |

#### Returns

Returns a value of type __string__

### convertFromContentToFile <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Convert from content to file_

#### Signature

```php
public static function convertFromContentToFile(string $fromContent, string $toFile, int $newProfileId): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| fromContent | string | :x: |
| toFile | string | :x: |
| newProfileId | int | :x: |

### convertFromContentToString <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Convert from content to string_

#### Signature

```php
public static function convertFromContentToString(string $fromContent, int $newProfileId): string
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| fromContent | string | :x: |
| newProfileId | int | :x: |

#### Returns

Returns a value of type __string__

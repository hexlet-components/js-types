<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=js-types">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# js-types

[![CI](https://github.com/hexlet-components/js-types/actions/workflows/nodeci.yml/badge.svg)](https://github.com/hexlet-components/js-types/actions/workflows/nodeci.yml)
[![Check](https://github.com/hexlet-components/js-types/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/js-types/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=js-types), образовательного проекта.

## Зачем это нужно

Помеченные данные: к значению приклеивается ярлык типа, и дальше по нему можно ветвиться. Так собирают диспетчеризацию вручную, до того как в языке появятся классы и интерфейсы.

Нужна курсам, где показывают, что «тип» это не магия компилятора, а всего лишь ещё одно значение рядом с данными.

## Install

```sh
npm install @hexlet/tagged-types
```

## Usage example

```javascript
import { attach, typeTag, contents } from '@hexlet/tagged-types';

const data = 'text, pair, list or others';
const tag = attach('typeOfTag', data);
// ('typeOfTag', 'text, pair, list or others')

typeTag(tag); // 'typeOfTag'
contents(tag); // 'text, pair, list or others'
```

For more information, see the [Full Documentation](https://github.com/hexlet-components/js-types/tree/master/docs)

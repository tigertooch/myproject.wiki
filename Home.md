import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root'
})
export class EnumToMapService {
  enumToMap(enumObj: any): Map<string, any> {
    const enumMap = new Map<string, any>();
    for (const key in enumObj) {
      if (typeof enumObj[key] !== 'number') {
        enumMap.set(key, enumObj[key]);
      }
    }
    return enumMap;
  }
}

import { Component } from '@angular/core';
import { EnumToMapService } from './enum-to-map.service';

enum MyKeys {
  Key1 = 'key1',
  Key2 = 'key2',
  Key3 = 'key3'
}

@Component({
  selector: 'app-example',
  template: `
    <div>
      <h3>Enum to Map Example</h3>
      <p>Value for Key1: {{ valueForKey1 }}</p>
      <p>Value for Key2: {{ valueForKey2 }}</p>
    </div>
  `
})
export class ExampleComponent {
  valueForKey1: any;
  valueForKey2: any;

  constructor(private enumToMapService: EnumToMapService) {
    const myEnumMap = this.enumToMapService.enumToMap(MyKeys);
    this.valueForKey1 = myEnumMap.get('Key1');
    this.valueForKey2 = myEnumMap.get('Key2');
  }
}
〒271-0053 千葉県松戸市中根115-6 UR都市機構プロムナード北松戸4号棟204室
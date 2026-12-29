# archimate32

An OWL rendering of the ArchiMate 3.2 metamodel, with labels, definitions, and examples in English and Japanese. The IRIs under `http://example.org/archimate32#` are placeholders.

```turtle
:Service a owl:Class ;
    :isAbstract true ;
    rdfs:label "Service"@en, "サービス"@ja ;
    rdfs:subClassOf :BehaviorElement,
        [ a owl:Restriction ; owl:allValuesFrom :InternalBehaviorElement ; owl:onProperty :serves ] ;
    skos:definition "A defined piece of behavior offered to others, hiding how it is carried out."@en, "決められた形で外部に提供される振る舞い。内部でどう実行されるかは見せない。"@ja .
```

This is an unofficial work and is not affiliated with The Open Group. ArchiMate is a registered trademark of The Open Group.

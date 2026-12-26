# Добро пожаловать в DevInsights

Этот репозиторий содержит статьи и материалы, охватывающие широкий спектр тем, связанных с разработкой программного обеспечения и управлением командами. Здесь можно найти практические советы, лучшие практики, архитектурные подходы, методологии управления, а также личный опыт и рекомендации по эффективной работе команд и развитию IT-проектов.

# Содержимое

## Архитектура кода и приложений

Раздел посвящен принципам и практикам построения архитектуры программного обеспечения на уровне кода и приложений: от фундаментальных структур до современных шаблонов, обеспечивающих масштабируемость, читаемость и поддерживаемость систем.

- **Справочник разработчика:**
    - [Управление памятью, типы и контракты данных в современном C#](DevGuideMemoryManagementCSharp/readme.md)
    - [Вариантность обобщённых интерфейсов в C#](VarianceCSharp/readme.md)
    - [DDD в исходном коде](DDDInSourceCodeDotNetQuickGuide/readme.md)
    - [DDD Events: хрупкость против надёжности](DDDEvents/readme.md)
    - [Принцип подстановки Лисков (LSP) взгляд через теорию множеств и контракты](LSPPrinciple/readme.md)
- [Function Object - как основа бизнес логики приложения](FunctionObject/readme.md)
- [Снижаем когнитивную сложность при проектировании архитектуры приложения](ReducingCognitiveComplexity/readme.md)
- [Шаблон проектирования Buffer](BufferPattern/readme.md)
- [Архитектура подсистемы управления заданиями](TaskMangementArchitecture/readme.md)
- [Использование Lazy с Dependency Injection](LazyDependencyInjection/readme.md)
- [Теневое логирование через события](DecoupledLogging/readme.md)
- [Ортогональная архитектура ПО — инфоцыганский buzzword](OrthogonalBuzzword/readme.md)
- [Эксклюзивный доступ к объектам в .NET](LockedValueFactory/readme.md)
- [Распределённая мультиагентная архитектура в AI-ассистентах для программирования: от монолита к экосистеме навыков](DMAA/readme.md)
- [Архитектура асинхронности в .NET: Почему угон потоков (Thread Hijacking) — это не баг дебаггера, а фундаментальная архитектура рантайма](ThreadHijacking/readme.md)
    - [Workflow Isolation: строим внутрипроцессных акторов в .NET без фреймворков](WorkflowIsolation/readme.md)
    - [Почему `Channels + Actor` это эволюция, а не просто Event-Driven Architecture](WhyChannelsPlusActorIsEvolution/readme.md)
- [Догматизм против Прагматизма: Как «архитектурные наци» губят коммерческий код](ArchitecturalPurism/readme.md)
- [Парадигма продуктовой алгоритмизации: компромисс между когнитивной нагрузкой, экономикой инфраструктуры и зрелостью системного управления](ParadigmProductAlgorithmization/readme.md)
- [Комбинаторный взрыв фреймворков как следствие магического мышления](CombinatorialExplosionFrameworksMagicalThinking/readme.md)
- [От DNS до Service Mesh: управление адресацией и трафиком в распределённых приложениях](FromDNSToServiceMesh/readme.md)
- [Сквозь маркетинговый шум: Инженерная деконструкция систем хранения данных](EngineeringDeconstructionDataStorageSystems/readme.md)
- [Когда использовать FSM в реальной жизни: как укротить сложность и написать минимум кода](FSMInRealWorldProjects/readme.md)
- [Как правильно выбирать задачи для LLM и избегать архитектурных ошибок](HowChooseRightTasksForLLM/readme.md)
- [Предел тренда "позвольте модели решать"](LetModelDecideTrendLimit/readme.md)

## Инструменты разработки

Раздел посвящен обзору ключевых инструментов, используемых в современной разработке ПО, материалы помогут разработчикам и архитекторам выбирать и эффективно использовать подходящие инструменты для своих проектов.

- [Разработка в удалённых контейнерах](SshRemoteContainers/readme.md)
- [AI ассистенты — подход wiki-first](AIAssistantWikiFirst/readme.md)
- [Как сделать тестирование запросов к СУБД на тестовых данных надежным](MakeDBMSQueryTestingReliableUsingTestData/readme.md)
- [Elasticsearch (ES) не является полноценной базой данных](ElasticsearchNotFullFledgedDatabase/readme.md)
- [Почему ИИ не заменит сильных разработчиков - дело не в коде, а в цене ошибки](WhyAIWontReplaceDevelopers/readme.md)
- [Ренессанс TDD в эпоху нейросетей: как превратить вайб-кодинг в Relaxed Engineering](RelaxedEngineering/readme.md)
- [Relaxed Engineering vs. Spec-Driven Development: два подхода к контролю ИИ в инженерном конвейере](RelaxedEngineeringVsSDD/readme.md)

## Алгоритмы

Раздел посвящен алгоритмам, которые используются для решения практических задач.

- [Масштабируемое слияние рангов (Scaled Rank Fusion)](ScaledRankFusion/readme.md)
- [Форматированный Output в LLM: механика, контроль и оптимизация для локального инференса](FormattedLLMOutput/readme.md)
- [Теорема Байеса в реальной жизни - это не про формулу](BayesInRealLife/readme.md)
- [Эти волшебные осцилляторы](Oscillators/readme.md)

## Управление

Раздел посвящен практическим подходам к управлению командами разработки и не только.

 - [Манипулятивный стратег](ManipulativeStrategist/readme.md)
 - [Ценностные искажения в командах](ValueDistortionsInTeams/readme.md)
 - [Ошибки делегирования](DelegationErrors/readme.md)
 - [Очарование перспективами](EnchantmentByProspects/readme.md)
 - [Отсутствие сопротивления вышестоящему руководству](LackOfResistanceToSeniorManagement/readme.md)
 - [Комплекс благодетеля](BenefactorComplex/readme.md)
 - [Отсутствие программ развития для сильных специалистов](LackOfProgramsForStrongSpecialists/readme.md)
 - [Решения на основе личной симпатии или антипатии](DecisionsBasedOnPersonalLikesOrDislikes/readme.md)
 - [Снижение требований под слабых участников команды](LoweringRequirementsForWeakTeamMembers/readme.md)
 - [Привлечение гуру со стороны](BringingInGuruFromOutside/readme.md)
 - [Культ мускулинных интеллектуалов](MuscularIntellectual/readme.md)
 - [Менеджер - Мама утка](MotherDuck/readme.md)
 - [Почему паразиты побеждают](WhyParasitesWin/readme.md)
 - [Как не потерять фокус задачи из-за перенапряжения](HowToStayFocused/readme.md)
 - [Короли трущоб](SlumKings/readme.md)
 - [Свадебные генералы ИТ-индустрии](ItFigureheads/readme.md)
 - [Стратегическое совещание по критической инцидентной ситуации](CriticalIncidentStrategicMeeting/readme.md)
 - [Барьер компетентности: почему нельзя управлять тем, чего не понимаешь](CompetenceBarrier/readme.md)
 - [Ловушка внутреннего сценариста: как виртуальные реальности нашего мышления подменяют личность](TheInnerScriptwriterTrap/readme.md)
 - [Спор ради спора, когда диалог становится игрой в статус](ArgueForTheSakeOfArguing/readme.md)
 - [Знания с side effects и без: как оценивать технических специалистов, не путая потенциал с результатом](KnowledgeWithSideEffects/readme.md)
 - [Почему ты интеллектуальный чёрт](IntellectualDemon/readme.md)
 - [Визуальное мышление в прошлом — мозг в растерянности](VisualThinkingInThePast/readme.md)
 - [Ловушка очевидности: почему «простые» решения рождают деструктивные мысли и как с этим бороться](TheObviousnessTrap/readme.md)
 - [Как беспокойство управляет управленцами](HowAnxietyDrivesManagers/readme.md)
 - [Зачем требовать от программиста знание математики? Развенчиваем главный миф индустрии](RequireProgrammerToKnowMathematics/readme.md)
 - [Эффект зеркала или подмена целей при найме сотрудников](MirrorEffect/readme.md)
 - [Деструктивное мышление лиц, принимающих решения: механизмы влияния на взаимодействующие субъекты](DestructiveThinkingLeaders/readme.md)
 - [Как работать с тревожным разработчиком](HowToWorkWithAnxiousDeveloper/readme.md)
 - [Крепостные микросервисы: как ИТ-отдел стал придворным театром современного бизнеса](SerfMicroservicesITDepartmentCourtTheater/readme.md)
 - [Иллюзия инженерии: Почему управление - это искусство понимания человека, а не настройка KPI](ManagementIllusionOfEngineering/readme.md)
 - [Самосаботаж руководства: почему боссы уничтожают собственный бизнес](ExecutiveSelfSabotage/readme.md)
 - [Некомпенсируемый актив: почему способность держать слово дороже любых компетенций](NonCompensableAsset/readme.md)

 ## О том, и об этом

 Ну, о том, и об этом тоже, но помаленьку.

- [Двойные стандарты: почему ИИ пугает дилетантов?](WhyDoesAIFrightenAmateurs/readme.md)
- [О стерильности и бузе, почему борцы за чистоту языка обкрадывают сами себя](GrammarNazisMustGo/readme.md)
- [ИИ-аристократия: кто на самом деле стоит за фасадом Anthropic](AIAristocracyBehindOfAnthropic/readme.md)
- [Приватность под угрозой: как диалоги с ИИ превращаются в компромат на вас](PrivacyIsUnderThreat/readme.md)
- [Трудности трансляции: почему выражать мысли — это отдельный навык и как ИИ помогает визуалам](ExpressingThoughtsSeparateSkill/readme.md)
- [Диктатура клика: как коммерциализация уничтожает интеллектуальную среду интернета](ClickDictatorship/readme.md)
- [Как готовить сложные доклады](HowPrepareComplexPresentations/readme.md)
- [Кризис института критики: От анализа смыслов к эндорфиновому снобизму](CrisisInstitutionOfCriticism/readme.md)
- [Эволюция душноты: как закон коллективного разума превратился в триумф коллективной серости](EvolutionOfStiflingness/readme.md)
- [Добро пожаловать в цифровой вольер: как YouTube воскресил человеческие зоопарки](WelcomeToDigitalEnclosure/readme.md)
- [Искусство интеллектуальной войны: Тактика спора по заветам Сунь-Цзы](ArtOfIntellectualWarfareSunTzu/readme.md)
- [Ловушка выстраданного счастья: почему мы обесцениваем то, что достаётся легко](TrapHardWonHappiness/readme.md)
- [Ловушка красивых графиков: почему трёхфазную сеть придумали не ради гармонии, и в чём разница между знанием и пониманием](KnowledgeUnderstandingDifference/readme.md)

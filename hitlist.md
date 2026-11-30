part_001.txt	178	public static class BattleCharacterColliderExtensions // TypeDefIndex: 66
part_001.txt	198	public static class BattleCharacterImmuneStateExtensions // TypeDefIndex: 67
part_001.txt	206	public static class BattleCharacterKnockdownExtensions // TypeDefIndex: 68
part_001.txt	214	public static class BattleCharacterRobberStateExtensions // TypeDefIndex: 69
part_001.txt	225	public static class BattleCharacterShoulderViewExtensions // TypeDefIndex: 70
part_001.txt	242	public static class BattleCharacterStaminaExtensions // TypeDefIndex: 71
part_001.txt	271	public static class BattleCharacterTransformExtensions // TypeDefIndex: 72
part_001.txt	333	private sealed class BreachEntityExtensions.<GetShelvingBreachItems>d__4 : IEnumerable<InventoryItemDescription>, IEnumerable, IEnumerator<InventoryItemDescription>, IEnumerator, IDisposable // TypeDefIndex: 77
part_001.txt	378	private sealed class BreachEntityExtensions.<GetStorageBreachItems>d__6 : IEnumerable<InventoryItemDescription>, IEnumerable, IEnumerator<InventoryItemDescription>, IEnumerator, IDisposable // TypeDefIndex: 78
part_001.txt	423	private sealed class BreachEntityExtensions.<GetVehicleTrunkBreachItems>d__8 : IEnumerable<InventoryItemDescription>, IEnumerable, IEnumerator<InventoryItemDescription>, IEnumerator, IDisposable // TypeDefIndex: 79
part_001.txt	543	public static class CameraEntityExtensions // TypeDefIndex: 85
part_001.txt	563	public static class CharacterTransformExtensions // TypeDefIndex: 101
part_001.txt	660	public static class InteractEntityBoundingExtension // TypeDefIndex: 136
part_001.txt	806	public static class SubscribeEntityInteractExtension // TypeDefIndex: 194
part_001.txt	1106	public class AimModeSystem : System<ValueTuple<RequestModel<AimModeDescription>, IBattleCharacterStateModel, IWeaponModel, IPrimitiveModel<AimModeDescription>>> // TypeDefIndex: 333
part_001.txt	1128	public class BattleCharacterDamageZoneCollisionSystem : System<ValueTuple<int, BodyIdModel, ITransformModel, BattleCharacterDamageZoneModel>> // TypeDefIndex: 336
part_001.txt	1145	public class BattleCharacterInterruptionsByCharacterControllerSystem : System<ValueTuple<CharacterControllerModel, IEventModel, IEventModel, CharacterInterruptModel, CharacterCargoModel, ITransformModel>> // TypeDefIndex: 337
part_001.txt	1160	public abstract class BattleCharacterStaminaSystem : System<ValueTuple<int, BattleCharacterStaminaModel, BattleCharacterStaminaDamageModel, IBattleCharacterStateModel>> // TypeDefIndex: 338
part_001.txt	1174	public class BattleCharactersPhysicsContactEventsSystem : System<IEventsSet<BattleCharacterContactEventData>> // TypeDefIndex: 339
part_001.txt	1192	public abstract class CarControllerApplyCarInputByDriverSystem : System<ValueTuple<PhysicsBodyId, CarDriveInputModel, CarSteeringInputModel, CarHandBrakeInputModel, IPrimitiveModel<CarMoveInputDescription>, CarControlOwnerModel, IPrimitiveModel<bool>, ValueTuple<CarDescription, VelocityModel, VehicleTransformModel, CarSteeringModel, VehicleSleepTickDataModel, CarStateTickDataModel, IPrimitiveModel<bool>, ValueTuple<CarBurnoutInputModel, VehicleTransformTickDataModel, CarBurnoutTickDataModel, VehicleSeatsModel, VehicleEngineModel>>>> // TypeDefIndex: 340
part_001.txt	1224	public class CarControllerApplyCarInputByParkingSystem : System<ValueTuple<PhysicsBodyId, CarDriveInputModel, IPrimitiveModel<CarMoveInputDescription>, CarControlOwnerModel, IPrimitiveModel<bool>, CarSteeringModel, IPrimitiveModel<bool>, ValueTuple<VehicleTransformTickDataModel>>> // TypeDefIndex: 342
part_001.txt	1238	public class CarControllerApplyCarInputByPartialPredictionSystem : System<ValueTuple<PhysicsBodyId, CarDriveInputModel, IPrimitiveModel<CarMoveInputDescription>, CarDescription, VehicleTransformTickDataModel, IPrimitiveModel<bool>, CarHandBrakeInputModel, ValueTuple<CarStateTickDataModel, CarBurnoutInputModel>>> // TypeDefIndex: 343
part_001.txt	1258	public class CarControllerApplyFrictionSystem : System<ValueTuple<PhysicsBodyId, CarTireFrictionSettingsModel, VehicleLinksTickDataModel, VehicleSleepTickDataModel, ValueTuple<VehicleWheelGroundTickDataModel, VehicleWheelLinkTickDataModel, CarWheelFrictionTickDataModel>[]>> // TypeDefIndex: 344
part_001.txt	1272	public class CarControllerBlockedFrictionSystem : System<ValueTuple<VehicleSleepTickDataModel, ValueTuple<CarWheelFrictionTickDataModel, VehicleWheelGroundTickDataModel, VehicleWheelLoadTickDataModel>[]>> // TypeDefIndex: 345
part_001.txt	1283	public class CarControllerBurnoutFrictionSystem : System<ValueTuple<CarBurnoutSettingsModel, VehicleSleepTickDataModel, ValueTuple<CarWheelFrictionTickDataModel, VehicleWheelGroundTickDataModel, VehicleWheelLoadTickDataModel, CarWheelBurnoutStateTickDataModel>[]>> // TypeDefIndex: 346
part_001.txt	1294	public class CarControllerBurnoutSystem : System<ValueTuple<PhysicsBodyId, CarDescription, CarBurnoutSettingsModel, VehicleTransformTickDataModel, VehicleSleepTickDataModel, CarBurnoutTickDataModel, IPrimitiveModel<bool>, ValueTuple<CarBurnoutInputModel, CarSteeringModel, CarSteeringSettingsModel, ValueTuple<VehicleWheelGroundTickDataModel, CarWheelBurnoutStateTickDataModel, VehicleWheelLinkTickDataModel>[], bool>>> // TypeDefIndex: 347
part_001.txt	1330	public class CarControllerCalculateSlipParamsSystem : System<ValueTuple<int, CarTireFrictionSettingsModel, VehicleSleepTickDataModel, CarBurnoutTickDataModel, ValueTuple<VehicleWheelGroundTickDataModel, CarWheelFrictionTickDataModel, VehicleWheelSlipRatioModel, VehicleWheelSlipAngleModel>[], bool>> // TypeDefIndex: 348
part_001.txt	1374	public class CarControllerCombinedFrictionSystem : System<ValueTuple<VehicleSleepTickDataModel, ValueTuple<CarWheelFrictionTickDataModel, VehicleWheelGroundTickDataModel, VehicleWheelLoadTickDataModel>[]>> // TypeDefIndex: 350
part_001.txt	1394	public class CarControllerControlOwnerSystem : System<ValueTuple<CarControlOwnerModel, VehicleSeatsModel, CarStateTickDataModel>> // TypeDefIndex: 351
part_001.txt	1408	public class CarControllerDirtLevelSystem : System<ValueTuple<VelocityModel, VehicleDirtLevelModel, ValueTuple<IPrimitiveModel<bool>, IPrimitiveModel<byte>>[]>> // TypeDefIndex: 352
part_001.txt	1422	public class CarControllerDownForceSystem : System<ValueTuple<PhysicsBodyId, CarDescription, VehicleTransformTickDataModel, VehicleSleepTickDataModel>> // TypeDefIndex: 353
part_001.txt	1436	public class CarControllerDragSystem : System<ValueTuple<PhysicsBodyId, CarPhysicsDragSettingsModel, VehicleSleepTickDataModel, VehicleWheelGroundTickDataModel[]>> // TypeDefIndex: 354
part_001.txt	1450	public class CarControllerFlipSystem : System<ValueTuple<PhysicsBodyId, CarDescription, CarSteeringModel, CarSteeringSettingsModel, VehicleSleepTickDataModel, CarStateTickDataModel, IPrimitiveModel<bool>, ValueTuple<VehicleWheelGroundTickDataModel[], bool>>> // TypeDefIndex: 355
part_001.txt	1471	public class CarControllerMovementStateSystem : System<ValueTuple<PhysicsBodyId, VehicleTransformTickDataModel, CarStateTickDataModel, CarDriveInputModel, CarDescription, CarUpgradesSettingsModel, CarUpgradesSlotsModel>> // TypeDefIndex: 356
part_001.txt	1495	public class CarControllerPreparePhysicsForSubTickSystem : System<ValueTuple<PhysicsBodyId, VehicleTransformTickDataModel, VehicleLinksTickDataModel, ValueTuple<VehicleWheelDescription, VehicleWheelLinkTickDataModel>[]>> // TypeDefIndex: 357
part_001.txt	1515	public class CarControllerPreparePhysicsForTickSystem : System<ValueTuple<PhysicsBodyId, VehicleSuspensionSettingsModel, CarDescription, CarTireFrictionSettingsModel, CarUpgradesSettingsModel, CarUpgradesSlotsModel, VehicleTransformTickDataModel, ValueTuple<VehicleLinksTickDataModel, VehicleSleepTickDataModel, ValueTuple<VehicleWheelDescription, VehicleWheelGroundTickDataModel, VehicleWheelLoadTickDataModel, VehicleWheelLinkTickDataModel, VehicleWheelSuspensionLimitTickDataModel, CarWheelFrictionTickDataModel>[]>>> // TypeDefIndex: 358
part_001.txt	1544	public class CarControllerStuckSurfaceSystem : System<ValueTuple<PhysicsBodyId, CarStateTickDataModel, IPrimitiveModel<bool>, VehicleSleepTickDataModel, VehicleWheelGroundTickDataModel[], bool>> // TypeDefIndex: 359
part_001.txt	1576	public class CarControllerTransmissionSystem : System<ValueTuple<PhysicsBodyId, CarHandling, CarTransmissionModel, CarTransmissionSettingsModel, CarUpgradesSettingsModel, CarUpgradesSlotsModel, CarDriveInputModel, ValueTuple<VehicleSleepTickDataModel>>> // TypeDefIndex: 361
part_001.txt	1602	public class CarControllerWheelApplyInputSystem : System<ValueTuple<int, PhysicsBodyId, CarDriveInputModel, CarHandBrakeInputModel, CarDescription, CarTransmissionSettingsModel, CarTransmissionModel, ValueTuple<CarUpgradesSettingsModel, CarUpgradesSlotsModel, CarStateTickDataModel, CarBurnoutTickDataModel, VehicleSleepTickDataModel, ValueTuple<VehicleWheelDescription, VehicleWheelGroundTickDataModel, CarWheelFrictionTickDataModel>[]>>> // TypeDefIndex: 362
part_001.txt	1636	public class CarControllerWheelFrictionMaxPossibleForcesSystem : System<ValueTuple<int, VehicleSleepTickDataModel, ValueTuple<VehicleWheelGroundTickDataModel, VehicleWheelLoadTickDataModel, CarWheelFrictionTickDataModel>[]>> // TypeDefIndex: 363
part_001.txt	1652	public class CarControllerWheelFrictionSlipVelocitiesSystem : System<ValueTuple<int, VehicleSleepTickDataModel, ValueTuple<VehicleWheelGroundTickDataModel, CarWheelFrictionTickDataModel>[]>> // TypeDefIndex: 364
part_001.txt	1667	public class CarControllerWheelGroundCheckSystem : VehicleControllerWheelGroundCheckSystem // TypeDefIndex: 365
part_001.txt	1684	public class CarControllerWheelMovementDataSystem : System<ValueTuple<int, PhysicsBodyId, CarSteeringModel, CarDescription, VehicleTransformTickDataModel, VehicleSleepTickDataModel, ValueTuple<VehicleWheelDescription, VehicleWheelLinkTickDataModel, VehicleWheelGroundTickDataModel, CarWheelFrictionTickDataModel>[]>> // TypeDefIndex: 366
part_001.txt	1704	public class CarControllerWheelSuspensionSystem : VehicleControllerWheelSuspensionSystem // TypeDefIndex: 367
part_001.txt	1721	public class CharacterControllerAirObstaclesSystem : System<ValueTuple<int, CharacterControllerModel, IEventsSet<BattleCharacterContactEventData>>> // TypeDefIndex: 372
part_001.txt	1749	public class CharacterControllerAirTriggersSystem : System<ValueTuple<CharacterControllerModel, BattleCharacterDamageZoneModel>> // TypeDefIndex: 373
part_001.txt	1794	public class CharacterControllerExtraHorizontalVelocitySystem : System<ValueTuple<CharacterControllerModel, float, float, BattleCharacterDamageZoneModel>> // TypeDefIndex: 376
part_001.txt	1830	public class CharacterControllerExtraVerticalVelocitySystem : System<ValueTuple<int, CharacterControllerModel, float, BattleCharacterDamageZoneModel>> // TypeDefIndex: 377
part_001.txt	1909	public class CharacterControllerGroundAndWaterCheckBySphereCastSystem : System<ValueTuple<int, CharacterControllerModel, IBattleCharacterStateModel, KnockdownModel>> // TypeDefIndex: 380
part_001.txt	1988	public class CharacterControllerImpulseVelocitySystem : System<ValueTuple<CharacterControllerModel, ITransformModel, KnockdownModel, BattleCharacterDamageZoneModel>> // TypeDefIndex: 382
part_001.txt	2017	public class CharacterControllerInputVelocitySystem : System<ValueTuple<int, CharacterControllerModel, MoveSpeedModel, IPrimitiveModel<bool>, IEventModel, BattleCharacterDamageZoneModel>> // TypeDefIndex: 384
part_001.txt	2111	public class CharacterControllerStartJumpSystem : System<ValueTuple<CharacterControllerModel, IEventModel, BattleCharacterDamageZoneModel>> // TypeDefIndex: 386
part_001.txt	2182	public class CharacterControllerStickToGroundSystem : System<ValueTuple<PhysicsCharacterConfig, BodyIdModel, IPrimitiveModel<CharacterControllerStateDescription>, ICapsuleColliderParamsModel, CharacterControllerGroundModel, GroundConstraintsModel, IBattleCharacterStateModel, ValueTuple<IEventModel>>> // TypeDefIndex: 390
part_001.txt	2224	public class CharacterControllerStuckInFallingSystem : System<ValueTuple<CharacterControllerModel, ITransformModel, LastPositionModel>> // TypeDefIndex: 393
part_001.txt	2320	public class CharacterGridSystem : System<ValueTuple<int, IPositionModel, IBattleCharacterStateModel, EntityGridModel>> // TypeDefIndex: 397
part_001.txt	2334	public class CharacterInsideVehicleUpdateTransformSystem : System<ValueTuple<int, ITransformModel, CharacterReplicatedTransformModel, InVehicleModel, IBattleCharacterStateModel>> // TypeDefIndex: 398
part_001.txt	2350	public class CharacterInsideVehicleUpdateVelocitySystem : System<ValueTuple<CharacterVelocityModel, IBattleCharacterStateModel>> // TypeDefIndex: 399
part_001.txt	2364	public class ClearBattleCharacterVehiclesInputSystem : System<ValueTuple<BattleCharacterCarInputModel, BattleCharacterHelicopterInputModel>> // TypeDefIndex: 401
part_001.txt	2397	public class FallDamageTrackSystem : System<ValueTuple<int, RequestModel<FallDamageTrackRequestDescription>, RequestModel<float>, FallDamageTrackModel, ITransformModel, IBattleCharacterStateModel>> // TypeDefIndex: 419
part_001.txt	2460	public class HealthAutoRestoreSystem : System<ValueTuple<HealthModel, KnockoutModel, RestoreHealthModel, IPrimitiveModel<PlayerRoleDescription>>> // TypeDefIndex: 434
part_001.txt	2471	public abstract class HelicopterControllerApplyHelicopterInputByDriverSystem : System<ValueTuple<PhysicsBodyId, HelicopterControlOwnerModel, HelicopterThrustInputModel, VehicleEngineModel, HelicopterTiltInputModel, HelicopterRotationInputModel, VehicleSleepTickDataModel, ValueTuple<VehicleSeatsModel>>> // TypeDefIndex: 435
part_001.txt	2520	public class HelicopterControllerChassisSystem : System<ValueTuple<PhysicsBodyId, VehicleTransformTickDataModel, VehicleLinksTickDataModel, HelicopterDescription, HelicopterChassisSettingsModel, VehicleSleepTickDataModel, ValueTuple<VehicleWheelSuspensionTickDataModel, VehicleWheelLinkTickDataModel, VehicleWheelGroundTickDataModel, HelicopterWheelFrictionTickDataModel, VehicleWheelLoadTickDataModel>[]>> // TypeDefIndex: 438
part_001.txt	2548	public class HelicopterControllerControlOwnerSystem : System<ValueTuple<HelicopterControlOwnerModel, VehicleSeatsModel>> // TypeDefIndex: 439
part_001.txt	2562	public class HelicopterControllerHandlingSystem : System<ValueTuple<PhysicsBodyId, VehicleTransformTickDataModel, HelicopterStateTickDataModel, VehicleEngineModel, HelicopterDescription, HelicopterHandlingSettingsModel, HelicopterThrustInputModel, ValueTuple<HelicopterTiltInputModel, HelicopterRotationInputModel, VehicleSleepTickDataModel>>> // TypeDefIndex: 440
part_001.txt	2603	public class HelicopterControllerPreparePhysicsForSubTickSystem : System<ValueTuple<PhysicsBodyId, VehicleTransformTickDataModel, VehicleLinksTickDataModel, ValueTuple<HelicopterWheelModel, VehicleWheelLinkTickDataModel>[]>> // TypeDefIndex: 441
part_001.txt	2623	public class HelicopterControllerPreparePhysicsForTickSystem : System<ValueTuple<PhysicsBodyId, VehicleSuspensionSettingsModel, HelicopterDescription, VehicleTransformTickDataModel, VehicleLinksTickDataModel, VehicleSleepTickDataModel, ValueTuple<HelicopterWheelModel, VehicleWheelGroundTickDataModel, VehicleWheelLinkTickDataModel, VehicleWheelSuspensionLimitTickDataModel, VehicleWheelLoadTickDataModel>[]>> // TypeDefIndex: 442
part_001.txt	2652	public class HelicopterControllerStateSystem : System<ValueTuple<HelicopterStateTickDataModel, VehicleSleepTickDataModel, VehicleWheelGroundTickDataModel[]>> // TypeDefIndex: 443
part_001.txt	2669	public class HelicopterControllerWheelGroundCheckSystem : VehicleControllerWheelGroundCheckSystem // TypeDefIndex: 444
part_001.txt	2686	public class HelicopterControllerWheelSuspensionSystem : VehicleControllerWheelSuspensionSystem // TypeDefIndex: 445
part_001.txt	2826	public class UpdatePhysicsScenePositionSystem : System<ValueTuple<int, PhysicsBodyId, ITransformModel, CharacterReplicatedTransformModel, LastPositionModel, CharacterControllerModel, IBattleCharacterStateModel>> // TypeDefIndex: 525
part_001.txt	2842	public class UseEntityRequestHandleSystem : System<ValueTuple<int, RequestModel<ValueTuple<UseEntityCommandDescription, int>>, IPrimitiveModel<PlayerRoleDescription>, BreakColliderModel, RequestModel<int>, RequestModel<ValueTuple<CargoProductionWorkbenchInputDescription, int>>, RequestModel<ValueTuple<ProlongedInteractionInputDescription, MutuallyExclusiveProcessesDescription, int>>, ValueTuple<CharacterInterruptModel>>> // TypeDefIndex: 531
part_001.txt	2882	public class VehicleControllerDrownedPhysicsDragSystem : System<ValueTuple<PhysicsBodyId, VehicleWaterTickDataModel, VehicleSleepTickDataModel>> // TypeDefIndex: 532
part_001.txt	2896	public class VehicleControllerSuspensionLimitAddConstraintSystem : System<ValueTuple<PhysicsBodyId, VehicleSuspensionSettingsModel, VehicleTransformTickDataModel, VehicleLinksTickDataModel, VehicleSleepTickDataModel, ValueTuple<VehicleWheelGroundTickDataModel, VehicleWheelLinkTickDataModel, VehicleWheelSuspensionLimitTickDataModel>[]>> // TypeDefIndex: 533
part_001.txt	2910	public class VehicleControllerSuspensionLimitClearConstraintSystem : System<ValueTuple<VehicleSleepTickDataModel, VehicleWheelSuspensionLimitTickDataModel[]>> // TypeDefIndex: 534
part_001.txt	2924	public class VehicleControllerWaterCheckByCollisionsSystem : System<ValueTuple<PhysicsBodyId, VehicleTransformModel, VehicleDrownPointsDescription, VehicleWaterModel, VehicleWaterTickDataModel, VehicleSleepTickDataModel, bool>> // TypeDefIndex: 535
part_001.txt	2946	private class VehicleControllerWheelGroundCheckSystem.GroundInfoCalculationInput // TypeDefIndex: 536
part_001.txt	2961	private struct VehicleControllerWheelGroundCheckSystem.GroundInfoCalculationRayInput // TypeDefIndex: 537
part_001.txt	2970	private class VehicleControllerWheelGroundCheckSystem.GroundInfoCalculationOutput // TypeDefIndex: 538
part_001.txt	2981	private struct VehicleControllerWheelGroundCheckSystem.GroundInfoCalculationRayOutput // TypeDefIndex: 539
part_001.txt	2993	private sealed class VehicleControllerWheelGroundCheckSystem.<>c // TypeDefIndex: 540
part_001.txt	3011	public abstract class VehicleControllerWheelGroundCheckSystem : System<ValueTuple<int, PhysicsBodyId, VehicleLinksTickDataModel, VehicleSleepTickDataModel, PhysicsAwakeObserverModel, ValueTuple<VehicleWheelLinkTickDataModel, VehicleWheelGroundTickDataModel, IPrimitiveModel<byte>>[], bool, ValueTuple<bool>>> // TypeDefIndex: 541
part_001.txt	3103	public abstract class VehicleControllerWheelSuspensionSystem : System<ValueTuple<int, PhysicsBodyId, VehicleSuspensionSettingsModel, VehicleLinksTickDataModel, VehicleSleepTickDataModel, ValueTuple<VehicleWheelLoadTickDataModel, VehicleWheelLinkTickDataModel, VehicleWheelGroundTickDataModel, VehicleWheelSuspensionTickDataModel, IPrimitiveModel<bool>, VehicleWheelSpringModel>[], bool>> // TypeDefIndex: 542
part_001.txt	3129	public class VehicleTrunkPositionSystem : System<ValueTuple<int, bool, bool, Vector3, VehicleTransformModel, VehicleTrunkPositionModel>> // TypeDefIndex: 546
part_001.txt	3143	public class VehicleUpgradeHolderPositionSystem : System<ValueTuple<int, Vector3, Vector3, VehicleTransformModel, InteractPositionModel, InteractPositionModel>> // TypeDefIndex: 547
part_001.txt	3157	public class VehicleVsCharacterCollisionClientSystem : VehicleVsCharacterCollisionSystem // TypeDefIndex: 548
part_001.txt	3168	public abstract class VehicleVsCharacterCollisionSystem : IUpdateSystem // TypeDefIndex: 549
part_001.txt	3201	public class WarpPhysicsScenePositionSystem : System<ValueTuple<PhysicsBodyId, ITransformModel, CharacterControllerModel>> // TypeDefIndex: 550
part_001.txt	3216	public class WeaponAutoReloadSystem : System<ValueTuple<IEventModel, IWeaponModel, WeaponMagazineModel, FireModel, WeaponReloadModel, IntentionModel, AimingModel, ValueTuple<AimStateModel, SprintModel, CharacterValidationModel, QuickSlotSelectProgressModel, ItemActionProcessModel, RequestModel<QuickSlotDescription>, IInventoryModel, ValueTuple<InventoryUseItemModel, ReloadParamsModel, SelectedQuickSlotModel, IEquipSlotsModel, MeleeAttackModel, EmotionModel, CharacterCargoModel, ValueTuple<ProlongedInteractionModel>>>>> // TypeDefIndex: 551
part_001.txt	3238	public class WeaponSpreadArgsSystem : System<ValueTuple<IWeaponModel, WeaponSpreadArgsModel, IPrimitiveModel<float>, CharacterControllerModel, AimingModel, CrouchModel, CharacterVelocityModel, ValueTuple<BattleCharacterConfig>>> // TypeDefIndex: 553
part_001.txt	3399	public class BuilderLootInventoryEntityStreamReader : RuntimeEntityStreamReader // TypeDefIndex: 591
part_001.txt	3435	public class BuyerInventoryEntityStreamReader : LocationEntityStreamReader<LocationBuyerDescription> // TypeDefIndex: 594
part_001.txt	3521	public class ContainerInventoryEntityStreamReader : LocationEntityStreamReader<LocationContainerDescription> // TypeDefIndex: 601
part_001.txt	3741	public class PlotContainerInventoryEntityStreamReader : RuntimeEntityStreamReader // TypeDefIndex: 618
part_001.txt	3852	public class StorageInventoryEntityStreamReader : RuntimeEntityStreamReader // TypeDefIndex: 625
part_001.txt	3880	public class BuilderLootInventoryEntityDataBuilder : IEntityDataBuilder // TypeDefIndex: 627
part_001.txt	4450	private sealed class BattleEntityReplicationGridLayerDescription.<>c // TypeDefIndex: 665
part_001.txt	4542	public class BattleEntityReplicationGridLayerDescription // TypeDefIndex: 666
part_001.txt	4755	public class BattleEntityReadDescription // TypeDefIndex: 667
part_001.txt	4795	private sealed class BattleEntityReadDescriptions.<>c // TypeDefIndex: 668
part_001.txt	4953	private sealed class BattleEntityReadDescriptions.<>c__DisplayClass1_0 // TypeDefIndex: 669
part_001.txt	5097	private sealed class BattleEntityReadDescriptions.<>c__DisplayClass1_1 // TypeDefIndex: 670
part_001.txt	5223	public class BattleEntityReadDescriptions : IEnumerable<BattleEntityReadDescription>, IEnumerable // TypeDefIndex: 671
part_001.txt	5246	public class BattleEntityReplicationDescription : EnumItem // TypeDefIndex: 672
part_001.txt	5956	public static class ClanBattleCompetitorsTeamsSizeDescriptions // TypeDefIndex: 698
part_001.txt	6092	public static class WeaponAimCameraDescriptions // TypeDefIndex: 720
part_001.txt	8793	public static class VehicleLootEntityDescription // TypeDefIndex: 744
part_001.txt	8880	public static class SteamCurrencyDescriptions // TypeDefIndex: 775
part_001.txt	8914	public static class SteamLanguageDescriptions // TypeDefIndex: 776
part_001.txt	8948	public static class AlarmCameraConfigs // TypeDefIndex: 795
part_001.txt	9727	public static class HelicopterInteractionPointsDescriptions // TypeDefIndex: 943
part_001.txt	10139	public static class DamageZoneEffectDescriptions // TypeDefIndex: 980
part_001.txt	10599	public static class BattleCharacterAnimatorConfigs // TypeDefIndex: 1054
part_001.txt	10621	public static class BattleCharacterConfigs // TypeDefIndex: 1055
part_001.txt	10643	public static class BattleCharacterSkeletonDeformationConfigs // TypeDefIndex: 1056
part_001.txt	10665	public static class BattleCharacterStaminaConfigs // TypeDefIndex: 1057
part_001.txt	15049	public static class PhysicsCameraDescriptions // TypeDefIndex: 1200
part_001.txt	15163	public static class BattlePassRandomItemDescriptions // TypeDefIndex: 1213
part_001.txt	15284	public static class BattleCharacterDescription // TypeDefIndex: 1217
part_001.txt	15614	public class BattleCharacterSlotDescription : EnumItem // TypeDefIndex: 1236
part_002.txt	1323	public class WeaponAimCameraDescription : MyEnumItem // TypeDefIndex: 1360
part_002.txt	2677	public static class WeaponAimCameraDescriptionBinarySerializer // TypeDefIndex: 1381
part_002.txt	2977	public class HelicopterTrunkDescription : VehicleTrunkDescription // TypeDefIndex: 1455
part_002.txt	2998	public static class VehicleVsCharacterCollisionKnockdownByPressureSettings // TypeDefIndex: 1475
part_002.txt	3007	public static class VehicleVsCharacterCollisionKnockdownByVelocitySettings // TypeDefIndex: 1476
part_002.txt	3409	private sealed class TriggerConditionDescription.EventSourceEntityIsVehicleWithType.<>c__DisplayClass8_0 // TypeDefIndex: 1493
part_002.txt	3423	public class TriggerConditionDescription.EventSourceEntityIsVehicleWithType : TriggerConditionDescription, IEquatable<TriggerConditionDescription.EventSourceEntityIsVehicleWithType> // TypeDefIndex: 1494
part_002.txt	3674	public static class TriggerConditionDescriptionEventSourceEntityIsVehicleWithTypeBinarySerializer // TypeDefIndex: 1507
part_002.txt	3798	public class SteamCurrencyDescription : MyEnumItem // TypeDefIndex: 1564
part_002.txt	3817	public class SteamLanguageDescription : MyEnumItem // TypeDefIndex: 1565
part_002.txt	3825	public static class SteamCurrencyDescriptionBinarySerializer // TypeDefIndex: 1566
part_002.txt	3838	public static class SteamLanguageDescriptionBinarySerializer // TypeDefIndex: 1567
part_002.txt	3851	public class AlarmCameraConfig // TypeDefIndex: 1613
part_002.txt	3884	public static class AlarmCameraConfigBinarySerializer // TypeDefIndex: 1615
part_002.txt	7696	public class HelicopterInteractionPointsDescription : MyEnumItem // TypeDefIndex: 2075
part_002.txt	8037	public static class HelicopterInteractionPointsDescriptionBinarySerializer // TypeDefIndex: 2086
part_002.txt	8498	private sealed class DamageZoneDescription.<>c__DisplayClass9_0 // TypeDefIndex: 2199
part_002.txt	8512	public class DamageZoneDescription // TypeDefIndex: 2200
part_002.txt	8545	public class DamageZoneEffectDescription : MyEnumItem // TypeDefIndex: 2201
part_002.txt	8600	public static class DamageZoneDescriptionBinarySerializer // TypeDefIndex: 2202
part_002.txt	8613	public static class DamageZoneEffectDescriptionBinarySerializer // TypeDefIndex: 2203
part_002.txt	9658	public class ClanBattleCompetitorsTeamsSizeDescription : EnumItem // TypeDefIndex: 2323
part_002.txt	10050	public class ClanBattleTeamDescription : EnumItem // TypeDefIndex: 2331
part_002.txt	10227	public class LocationClanBattleTeamZoneDescription // TypeDefIndex: 2336
part_002.txt	10293	public static class ClanBattleCompetitorsTeamsSizeDescriptionBinarySerializer // TypeDefIndex: 2340
part_002.txt	10380	private sealed class LocationClanBattleTeamZoneDescriptionBinarySerializer.<>c // TypeDefIndex: 2347
part_002.txt	10410	public static class LocationClanBattleTeamZoneDescriptionBinarySerializer // TypeDefIndex: 2348
part_002.txt	10551	public class BattleCharacterAnimatorConfig // TypeDefIndex: 2418
part_002.txt	10570	private sealed class BattleCharacterAnimatorLayerDescription.<>c // TypeDefIndex: 2419
part_002.txt	10614	public class BattleCharacterAnimatorLayerDescription : EnumItem // TypeDefIndex: 2420
part_002.txt	10712	public class BattleCharacterAnimatorMaskDescription : EnumItem // TypeDefIndex: 2421
part_002.txt	10876	public static class BattleCharacterAnimatorMaskType // TypeDefIndex: 2422
part_002.txt	10882	public static class BattleCharacterAnimatorSettings // TypeDefIndex: 2423
part_002.txt	10889	public class BattleCharacterAnimatorSpineAdaptationDescription // TypeDefIndex: 2424
part_002.txt	10908	public static class BattleCharacterAnimatorSpineAdaptationDescriptions // TypeDefIndex: 2425
part_002.txt	10962	public class BattleCharacterAnimatorStateDescription : EnumItem // TypeDefIndex: 2426
part_002.txt	11357	public class BattleCharacterConfig // TypeDefIndex: 2427
part_002.txt	11597	public class BattleCharacterSkeletonDeformationConfig // TypeDefIndex: 2428
part_002.txt	11791	public class BattleCharacterStaminaConfig // TypeDefIndex: 2429
part_002.txt	13068	public static class BattleCharacterAnimatorConfigBinarySerializer // TypeDefIndex: 2450
part_002.txt	13081	public static class BattleCharacterConfigBinarySerializer // TypeDefIndex: 2451
part_002.txt	13094	public static class BattleCharacterSkeletonDeformationConfigBinarySerializer // TypeDefIndex: 2452
part_002.txt	13107	public static class BattleCharacterStaminaConfigBinarySerializer // TypeDefIndex: 2453
part_002.txt	14072	private sealed class LocationCameraDescription.<>c__DisplayClass23_0 // TypeDefIndex: 2727
part_002.txt	14090	public class LocationCameraDescription : MyEnumItem // TypeDefIndex: 2728
part_002.txt	14155	public class PhysicsCameraDescription : MyEnumItem // TypeDefIndex: 2729
part_002.txt	14188	private sealed class LocationCameraDescriptionBinarySerializer.<>c // TypeDefIndex: 2730
part_002.txt	14210	public static class LocationCameraDescriptionBinarySerializer // TypeDefIndex: 2731
part_002.txt	14223	public static class PhysicsCameraDescriptionBinarySerializer // TypeDefIndex: 2732
part_002.txt	15410	public class GarageEntityIds<TPlotVehicleSlotDescription> : IEquatable<GarageEntityIds<TPlotVehicleSlotDescription>> // TypeDefIndex: 2774
part_002.txt	16529	public class StorageEntityIds : IEquatable<StorageEntityIds> // TypeDefIndex: 2794
part_003.txt	376	public class BattlePassRandomItemDescription : MyEnumItem // TypeDefIndex: 2862
part_003.txt	594	public static class BattlePassRandomItemDescriptionBinarySerializer // TypeDefIndex: 2874
part_003.txt	2841	public struct VehicleVsCharacterSpecialCollisionData // TypeDefIndex: 2968
part_003.txt	3567	public class VehiclesWorldModel // TypeDefIndex: 3324
part_003.txt	3878	private sealed class WorldEntitiesSetModel.<GetEnumerator>d__5 : IEnumerator<int>, IEnumerator, IDisposable // TypeDefIndex: 3336
part_003.txt	3919	public class WorldEntitiesSetModel : IWorldEntitiesSetModel, IEnumerable<int>, IEnumerable // TypeDefIndex: 3337
part_003.txt	3949	public class WorldEntitiesModel // TypeDefIndex: 3338
part_003.txt	6537	public class VehicleWheelSpringModel // TypeDefIndex: 3363
part_003.txt	6571	public class VehicleWheelSlipRatioModel // TypeDefIndex: 3364
part_003.txt	6614	public class VehicleWheelSlipAngleModel // TypeDefIndex: 3365
part_003.txt	6646	public class VehicleWaterModel // TypeDefIndex: 3366
part_003.txt	6677	public class VehicleTrunkPositionModel : IPositionModel // TypeDefIndex: 3367
part_003.txt	6725	public class VehicleTrunkInventoriesModel : IEquatable<VehicleTrunkInventoriesModel> // TypeDefIndex: 3368
part_003.txt	6825	public class VehicleTrunkModel // TypeDefIndex: 3369
part_003.txt	6907	public class VehicleTransformModel : IPositionModel // TypeDefIndex: 3370
part_003.txt	6999	public class VehicleSuspensionSettingsOverrideModel // TypeDefIndex: 3371
part_003.txt	7047	public class VehicleSuspensionSettingsModel // TypeDefIndex: 3372
part_003.txt	7105	public class VehicleSpawnerPointsModel // TypeDefIndex: 3373
part_003.txt	7120	public class VehicleSpawnerModel // TypeDefIndex: 3374
part_003.txt	7160	private sealed class VehicleSlotsModel.<GetEnumerator>d__7<TVehicleSlotDescription, TVehicle> : IEnumerator<VehicleSlotModel<TVehicleSlotDescription, TVehicle>>, IEnumerator, IDisposable // TypeDefIndex: 3375
part_003.txt	7236	public class VehicleSlotsModel<TVehicleSlotDescription, TVehicle> : IEnumerable<VehicleSlotModel<TVehicleSlotDescription, TVehicle>>, IEnumerable // TypeDefIndex: 3376
part_003.txt	7309	public class VehicleSlotModel<TVehicleSlotDescription, TVehicle> // TypeDefIndex: 3377
part_003.txt	7376	public class VehicleSleepModel // TypeDefIndex: 3378
part_003.txt	7396	public class VehicleSeatsModel // TypeDefIndex: 3379
part_003.txt	7452	public class VehicleOwnerModel // TypeDefIndex: 3380
part_003.txt	7486	public class VehicleMapTransformUpdateModel // TypeDefIndex: 3381
part_003.txt	7503	public class VehicleMapTransformModel // TypeDefIndex: 3382
part_003.txt	7531	public class VehicleLootModel : IVehicleLootModel // TypeDefIndex: 3384
part_003.txt	7610	public class VehicleLootEntityInventoryModel // TypeDefIndex: 3385
part_003.txt	7674	public class VehicleLeaveModel // TypeDefIndex: 3386
part_003.txt	7701	public class VehicleExitModel // TypeDefIndex: 3387
part_003.txt	7739	public class VehicleEngineSettingsOverrideModel // TypeDefIndex: 3388
part_003.txt	7771	public class VehicleEngineSettingsModel // TypeDefIndex: 3389
part_003.txt	7797	public class CarEngineRulesModel : VehicleEngineRulesModel // TypeDefIndex: 3390
part_003.txt	7808	public class HelicopterEngineRulesModel : VehicleEngineRulesModel // TypeDefIndex: 3391
part_003.txt	7822	public abstract class VehicleEngineRulesModel // TypeDefIndex: 3392
part_003.txt	7839	public class VehicleEngineModel // TypeDefIndex: 3393
part_003.txt	7880	public class VehicleDirtLevelModel // TypeDefIndex: 3394
part_003.txt	7916	public class VehicleModel // TypeDefIndex: 3395
part_003.txt	8987	public class TriggerCondition.EventSourceEntityIsVehicleWithType : TriggerCondition, IEquatable<TriggerCondition.EventSourceEntityIsVehicleWithType> // TypeDefIndex: 3413
part_003.txt	9264	public class CharacterTransformModel : ITransformModel, IPositionModel, IRotationModel // TypeDefIndex: 3429
part_003.txt	9366	public class TransformModel : ITransformModel, IPositionModel, IRotationModel // TypeDefIndex: 3431
part_003.txt	9639	public class VehicleEngineTickDataModel // TypeDefIndex: 3442
part_003.txt	9651	public class VehicleLinksTickDataModel // TypeDefIndex: 3443
part_003.txt	9670	public class VehicleSleepTickDataModel // TypeDefIndex: 3444
part_003.txt	9681	public class VehicleTickDataModel : IEquatable<VehicleTickDataModel> // TypeDefIndex: 3445
part_003.txt	9803	public class VehicleTransformTickDataModel // TypeDefIndex: 3446
part_003.txt	9814	public class VehicleWaterTickDataModel // TypeDefIndex: 3447
part_003.txt	9825	public class VehicleWheelGroundTickDataModel // TypeDefIndex: 3448
part_003.txt	9852	public class VehicleWheelLinkTickDataModel // TypeDefIndex: 3449
part_003.txt	9868	public class VehicleWheelLoadTickDataModel // TypeDefIndex: 3450
part_003.txt	9881	public class VehicleWheelSuspensionLimitTickDataModel // TypeDefIndex: 3451
part_003.txt	9895	public class VehicleWheelSuspensionTickDataModel // TypeDefIndex: 3452
part_003.txt	10434	public class StorageBoxModel // TypeDefIndex: 3476
part_003.txt	10502	public class StorageBoxInventoryModel // TypeDefIndex: 3477
part_003.txt	10535	public class StorageBoxInitializeModel // TypeDefIndex: 3478
part_003.txt	10557	public class StorageBoxDestroyModel // TypeDefIndex: 3479
part_003.txt	11857	public class SelectedVehiclesModel<TVehicleSlotDescription, TVehicle> // TypeDefIndex: 3518
part_003.txt	11901	public class SelectedVehicleModel<TVehicle> // TypeDefIndex: 3519
part_003.txt	12402	public class RobberInventoryCostModel // TypeDefIndex: 3535
part_003.txt	12555	public class BattleCharacterRigidBodyEnabledModel : IRigidBodyEnabledModel // TypeDefIndex: 3538
part_003.txt	12604	public class RestoreHealthModel // TypeDefIndex: 3541
part_003.txt	14420	public abstract class CommonProlongedInteractionHandlerModel : ICommonProlongedInteractionHandlerModel // TypeDefIndex: 3586
part_003.txt	14457	private sealed class CommonProlongedInteractionHandlersModel.<>c__DisplayClass2_0 // TypeDefIndex: 3587
part_003.txt	14578	public class CommonProlongedInteractionHandlersModel // TypeDefIndex: 3588
part_003.txt	14605	public class ArrestLootModel : CommonProlongedInteractionHandlerModel // TypeDefIndex: 3590
part_003.txt	14650	public class ArrestModel : CommonProlongedInteractionHandlerModel // TypeDefIndex: 3591
part_003.txt	14696	public class ChargeCumulativeItemModel : CommonProlongedInteractionHandlerModel // TypeDefIndex: 3592
part_003.txt	14735	public class CheckHideObjectModel : CommonProlongedInteractionHandlerModel // TypeDefIndex: 3593
part_003.txt	14775	public class CloseSafeModel : CommonProlongedInteractionHandlerModel // TypeDefIndex: 3594
part_003.txt	14816	public class CollectChargedCargoRewardModel : CommonProlongedInteractionHandlerModel // TypeDefIndex: 3595
part_003.txt	14860	public class EvictModel : CommonProlongedInteractionHandlerModel // TypeDefIndex: 3596
part_003.txt	14907	public class FirstAidCabinetUseModel : CommonProlongedInteractionHandlerModel // TypeDefIndex: 3597
part_003.txt	14948	public class ForceArrestTargetModel : CommonProlongedInteractionHandlerModel // TypeDefIndex: 3598
part_003.txt	14992	public class GetAccessModel : CommonProlongedInteractionHandlerModel // TypeDefIndex: 3599
part_003.txt	15030	public class HackSecurityPanelModel : CommonProlongedInteractionHandlerModel // TypeDefIndex: 3600
part_003.txt	15069	public class InterruptArrestingModel : CommonProlongedInteractionHandlerModel // TypeDefIndex: 3601
part_003.txt	15110	public class RaidDefenseBlockModel : CommonProlongedInteractionHandlerModel // TypeDefIndex: 3602
part_003.txt	15151	public class RefillEquipModel : CommonProlongedInteractionHandlerModel // TypeDefIndex: 3603
part_003.txt	15196	public class RemoveDrillModel : CommonProlongedInteractionHandlerModel // TypeDefIndex: 3604
part_003.txt	15239	public class RemovePoopPileModel : CommonProlongedInteractionHandlerModel // TypeDefIndex: 3605
part_003.txt	15282	public class RepairBreachModel : CommonProlongedInteractionHandlerModel // TypeDefIndex: 3606
part_003.txt	15324	public class RepairDefenseBlockModel : CommonProlongedInteractionHandlerModel // TypeDefIndex: 3607
part_003.txt	15364	public class RepairLaunderingCableModel : CommonProlongedInteractionHandlerModel // TypeDefIndex: 3608
part_003.txt	15405	public class RepairSecurityPanelModel : CommonProlongedInteractionHandlerModel // TypeDefIndex: 3609
part_003.txt	15444	public class ResetAccessModel : CommonProlongedInteractionHandlerModel // TypeDefIndex: 3610
part_003.txt	15484	public class ReviveCharacterModel : CommonProlongedInteractionHandlerModel // TypeDefIndex: 3611
part_003.txt	15531	public class SetDrillModel : CommonProlongedInteractionHandlerModel // TypeDefIndex: 3612
part_003.txt	15576	public class TakeCargoModel : CommonProlongedInteractionHandlerModel // TypeDefIndex: 3613
part_003.txt	15651	public class TakeCashModel : CommonProlongedInteractionHandlerModel // TypeDefIndex: 3614
part_003.txt	15717	public class TakeLootNodeModel : CommonProlongedInteractionHandlerModel // TypeDefIndex: 3615
part_003.txt	15768	public class TakeLootObjectModel : CommonProlongedInteractionHandlerModel // TypeDefIndex: 3616
part_003.txt	15810	public class UnlockModel : CommonProlongedInteractionHandlerModel // TypeDefIndex: 3617
part_003.txt	15879	public class UnlockWithLockpickModel : CommonProlongedInteractionHandlerModel // TypeDefIndex: 3618
part_003.txt	15929	public class UseHideObjectModel : CommonProlongedInteractionHandlerModel // TypeDefIndex: 3619
part_003.txt	15969	public class UsePointOfInterestModel : CommonProlongedInteractionHandlerModel // TypeDefIndex: 3620
part_003.txt	16008	public class ProlongedInteractionModel // TypeDefIndex: 3621
part_003.txt	16517	public class PlotVehicleTrunkModel // TypeDefIndex: 3640
part_003.txt	16571	public class PlotVehicleTransformModel<TPlotVehicleSlotDescription, TVehicleDescription> : IPlotVehicleTransformModel // TypeDefIndex: 3642
part_003.txt	16650	public class PlotVehicleSlotCollidersModel<TPlotVehicleSlotDescription, TVehicleDescription> : IPlotVehicleSlotCollidersModel // TypeDefIndex: 3644
part_003.txt	16708	public class PlotCarModelAdapter : IPlotVehicleModelAdapter<CarDescription> // TypeDefIndex: 3646
part_003.txt	16728	public class PlotHelicopterModelAdapter : IPlotVehicleModelAdapter<HelicopterDescription> // TypeDefIndex: 3647
part_003.txt	16748	public static class PlotVehicleModelAdapters // TypeDefIndex: 3648
part_003.txt	16760	public abstract class PlotVehicleModel<TPlotVehicleSlotDescription, TVehicleDescription> : IPlotVehicleModel<TPlotVehicleSlotDescription, TVehicleDescription>, IPlotVehicleModel // TypeDefIndex: 3651
part_004.txt	564	public class PlotHelicopterModel : PlotVehicleModel<PlotHelicopterSlotDescription, HelicopterDescription>, IPlotVehicleModel<PlotHelicopterSlotDescription, HelicopterDescription>, IPlotVehicleModel // TypeDefIndex: 3664
part_004.txt	726	public class PlotContainerInventoryModel // TypeDefIndex: 3672
part_004.txt	759	public class PlotCarModel : PlotVehicleModel<PlotCarSlotDescription, CarDescription>, IPlotCarModel, IPlotVehicleModel<PlotCarSlotDescription, CarDescription>, IPlotVehicleModel // TypeDefIndex: 3674
part_004.txt	1048	public class PlayerVehiclesModel // TypeDefIndex: 3689
part_004.txt	2751	public class PhysicsDebugBattleCharacterGroundAndWaterCheckBySphereCastTickData // TypeDefIndex: 3722
part_004.txt	2786	public class PhysicsDebugBattleCharacterHeightAboveWaterTickData // TypeDefIndex: 3723
part_004.txt	2816	public class PhysicsDebugBattleCharacterSubTickData // TypeDefIndex: 3724
part_004.txt	2837	public class PhysicsDebugBattleCharacterTickData // TypeDefIndex: 3725
part_004.txt	2876	public class PhysicsDebugBattleCharacterWaterCheckByCollisionsTickData // TypeDefIndex: 3726
part_004.txt	2900	public class PhysicsDebugBattleCharacterWaterTickData // TypeDefIndex: 3727
part_004.txt	3219	private sealed class PartyVehiclesModel.<GetAllVehicles>d__6 : IEnumerable<int>, IEnumerable, IEnumerator<int>, IEnumerator, IDisposable // TypeDefIndex: 3732
part_004.txt	3269	public class PartyVehiclesModel // TypeDefIndex: 3733
part_004.txt	3299	public class PartyVehicleOwnerModel // TypeDefIndex: 3734
part_004.txt	3333	public class PartyVehicleExitModel // TypeDefIndex: 3735
part_004.txt	3371	public class PartyVehicleModel // TypeDefIndex: 3736
part_004.txt	3495	public class PartiesVehiclesModel // TypeDefIndex: 3738
part_004.txt	3516	public class OwnedVehiclesModel // TypeDefIndex: 3741
part_004.txt	4505	public class MapVehiclesModel // TypeDefIndex: 3770
part_004.txt	4529	public class MapVehicleModel // TypeDefIndex: 3771
part_004.txt	5383	public class LootEntityInventoryModel // TypeDefIndex: 3792
part_004.txt	6948	public class KinematicObjectTransformModel : IPositionModel // TypeDefIndex: 3838
part_004.txt	7152	public class InventoryUseItemModel // TypeDefIndex: 3845
part_004.txt	7204	public class CollectionInventorySlotStackModel : IInventoryStackModel // TypeDefIndex: 3846
part_004.txt	7224	public class InventorySlotStackModel : IInventoryStackModel // TypeDefIndex: 3848
part_004.txt	7245	public class PocketSlotStackModel : IInventoryStackModel // TypeDefIndex: 3849
part_004.txt	7265	private sealed class InventorySlotsModel.<>c__DisplayClass0_0 // TypeDefIndex: 3851
part_004.txt	7279	public class InventorySlotsModel : ReadOnlyDictionaryModel<InventorySlotDescription, IInventorySlotModel>, IInventorySlotsModel, IReadOnlyDictionaryModel<InventorySlotDescription, IInventorySlotModel>, IReadOnlyDictionary<InventorySlotDescription, IInventorySlotModel>, IEnumerable<KeyValuePair<InventorySlotDescription, IInventorySlotModel>>, IEnumerable, IReadOnlyCollection<KeyValuePair<InventorySlotDescription, IInventorySlotModel>> // TypeDefIndex: 3852
part_004.txt	7293	public class InventorySlotModel : IInventorySlotModel // TypeDefIndex: 3854
part_004.txt	7353	public class InventoryRevealIdModel // TypeDefIndex: 3857
part_004.txt	7379	public class InventoryPagesModel : IEnumerable<IInventoryModel>, IEnumerable // TypeDefIndex: 3859
part_004.txt	7428	public class CharacterInventoryModel : InventoryModel // TypeDefIndex: 3860
part_004.txt	7450	public class DynamicLinesCountInventoryModel : InventoryModel // TypeDefIndex: 3861
part_004.txt	7478	public abstract class InventoryModel : IInventoryModel // TypeDefIndex: 3863
part_004.txt	7515	public class StaticLinesCountInventoryModel : InventoryModel // TypeDefIndex: 3864
part_004.txt	7529	public class VehicleInventoryModel : InventoryModel // TypeDefIndex: 3865
part_004.txt	7547	public class EquipItemModel : IInventoryItemModel // TypeDefIndex: 3868
part_004.txt	7571	public class InventorySlotItemModel : IInventoryItemModel // TypeDefIndex: 3870
part_004.txt	7595	public class InventoryBackupModel // TypeDefIndex: 3871
part_004.txt	7636	public class InteractableObjectOpenedModel // TypeDefIndex: 3872
part_004.txt	7666	public class InteractRaycastModel // TypeDefIndex: 3873
part_004.txt	7691	public class InteractPositionModel : IPositionModel // TypeDefIndex: 3874
part_004.txt	7739	public class AreasInteractRuntimeEntityModel : IInteractEntityModel, IEquatable<AreasInteractRuntimeEntityModel> // TypeDefIndex: 3875
part_004.txt	7856	public class AreasInteractStaticEntityModel : IInteractEntityModel, IEquatable<AreasInteractStaticEntityModel> // TypeDefIndex: 3876
part_004.txt	7962	public static class InteractEntityModelBuilder // TypeDefIndex: 3878
part_004.txt	7970	public class RadiusInteractEntityModel : IInteractEntityModel, IEquatable<RadiusInteractEntityModel> // TypeDefIndex: 3879
part_004.txt	8090	public class InteractModel // TypeDefIndex: 3880
part_004.txt	8340	public class InVehicleModel // TypeDefIndex: 3892
part_004.txt	8633	public class BattleCharacterHitBoxAccessModel : IHitBoxAccessModel // TypeDefIndex: 3903
part_004.txt	8650	public class VehicleHitBoxAccessModel : IHitBoxAccessModel // TypeDefIndex: 3905
part_004.txt	9547	public class HealthModel // TypeDefIndex: 3922
part_004.txt	9684	public class GrenadeTransformModel : IPositionModel // TypeDefIndex: 3930
part_004.txt	10038	public class FurnitureLootEntityInventoryModel // TypeDefIndex: 3938
part_004.txt	10499	private sealed class BattleCharacterEquipAmmoModel.<>c__DisplayClass0_0 // TypeDefIndex: 3956
part_004.txt	10514	public class BattleCharacterEquipAmmoModel : ReadOnlyDictionaryModel<EquipAmmoOrArmorSlotDescription, IAmmoModel>, IEquipAmmoModel, IReadOnlyDictionaryModel<EquipAmmoOrArmorSlotDescription, IAmmoModel>, IReadOnlyDictionary<EquipAmmoOrArmorSlotDescription, IAmmoModel>, IEnumerable<KeyValuePair<EquipAmmoOrArmorSlotDescription, IAmmoModel>>, IEnumerable, IReadOnlyCollection<KeyValuePair<EquipAmmoOrArmorSlotDescription, IAmmoModel>> // TypeDefIndex: 3957
part_004.txt	10621	public class EnterLeaveVehicleRequestModel // TypeDefIndex: 3966
part_004.txt	10762	public class InventorySlotDurabilityModel : IDurabilityModel // TypeDefIndex: 3971
part_004.txt	11578	public class DamageZoneInitializeModel // TypeDefIndex: 4001
part_004.txt	11599	public class DamageZoneDestroyModel // TypeDefIndex: 4002
part_004.txt	11620	public class DamageZoneModel // TypeDefIndex: 4003
part_004.txt	12672	public class ContainerEntityInventoryModel // TypeDefIndex: 4050
part_004.txt	13262	public class ClanBattleVehicleTeamOwnerModel // TypeDefIndex: 4071
part_004.txt	13285	public class ClanBattleTeamZonesModel // TypeDefIndex: 4072
part_004.txt	13305	public class ClanBattleTeamModel // TypeDefIndex: 4073
part_004.txt	13581	public static class ClanBattleTeamRules // TypeDefIndex: 4080
part_004.txt	14532	public class ChangeVehicleTrunkEmptyFlagModel // TypeDefIndex: 4095
part_004.txt	14609	public class CharacterSpawnedVehicleModel // TypeDefIndex: 4098
part_004.txt	14649	public class CharacterReplicatedTransformModel // TypeDefIndex: 4100
part_004.txt	16142	public class CargoOpenWorkbenchSlotEntityInventoryModel // TypeDefIndex: 4129
part_004.txt	16352	public class CargoInventorySlotModel // TypeDefIndex: 4134
part_004.txt	16396	public class CargoInventoryPagesModel : IEnumerable<CargoInventoryModel>, IEnumerable // TypeDefIndex: 4135
part_004.txt	16449	public class CarCargoInventoryModel : CargoInventoryModel // TypeDefIndex: 4136
part_004.txt	16474	private sealed class CargoInventoryModel.<GetEnumerator>d__13 : IEnumerator<CargoInventorySlotModel>, IEnumerator, IDisposable // TypeDefIndex: 4137
part_004.txt	16516	public abstract class CargoInventoryModel : IEnumerable<CargoInventorySlotModel>, IEnumerable // TypeDefIndex: 4138
part_004.txt	16561	public class ShelvingCargoInventoryModel : CargoInventoryModel // TypeDefIndex: 4140
part_004.txt	16585	public class StaticSlotsCargoInventoryModel : CargoInventoryModel // TypeDefIndex: 4141
part_004.txt	17549	public class CarTrunkInventoryUpgradeSlotsModel<TCarUpgradeSlotDescription, TCarUpgradeDescription> : ICarTrunkInventoryUpgradeSlotsModel<TCarUpgradeSlotDescription, TCarUpgradeDescription>, IEnumerable<IPrimitiveModel<TCarUpgradeDescription>>, IEnumerable // TypeDefIndex: 4164
part_005.txt	898	public class CamerasModel // TypeDefIndex: 4193
part_005.txt	934	public class CameraModel // TypeDefIndex: 4194
part_005.txt	1025	public class BuyerEntityInventoryModel // TypeDefIndex: 4197
part_005.txt	1390	public class BuilderLootEntityInventoryModel // TypeDefIndex: 4207
part_005.txt	2254	public class PlotBuilderSlotModel.MainBuildingStorage : PlotBuilderSlotModel, IEquatable<PlotBuilderSlotModel.MainBuildingStorage> // TypeDefIndex: 4221
part_005.txt	2442	public class PlotBuilderSlotModel.OutbuildingStorage : PlotBuilderSlotModel, IEquatable<PlotBuilderSlotModel.OutbuildingStorage> // TypeDefIndex: 4223
part_005.txt	5835	public static class BattleTeamRule // TypeDefIndex: 4270
part_005.txt	6134	public class BattleEntityIdModel // TypeDefIndex: 4282
part_005.txt	6541	public class BattleCharacterStateModel : IBattleCharacterStateModel // TypeDefIndex: 4295
part_005.txt	6563	public class BattleCharacterStaminaDamageModel // TypeDefIndex: 4297
part_005.txt	6586	public class BattleCharacterStaminaModel // TypeDefIndex: 4298
part_005.txt	6629	public class BattleCharacterSlotModel // TypeDefIndex: 4299
part_005.txt	6696	public class BattleCharacterSlotsModel // TypeDefIndex: 4300
part_005.txt	6720	public class BattleCharacterPrivateModel // TypeDefIndex: 4301
part_005.txt	7406	public class BattleCharacterPoliceCarBreachStateModel // TypeDefIndex: 4302
part_005.txt	7440	public class BattleCharacterLootNotificationModel // TypeDefIndex: 4303
part_005.txt	7471	public class BattleCharacterLocationVehicleModel // TypeDefIndex: 4304
part_005.txt	7498	public class BattleCharacterHoldingCellModel // TypeDefIndex: 4305
part_005.txt	7518	public class BattleCharacterHelicopterInputModel // TypeDefIndex: 4306
part_005.txt	7619	public class BattleCharacterDamageZoneModel // TypeDefIndex: 4307
part_005.txt	7661	public struct BattleCharacterContactEventData // TypeDefIndex: 4308
part_005.txt	7667	public class BattleCharacterCarInputModel // TypeDefIndex: 4309
part_005.txt	7752	public class BattleCharacterCameraModel // TypeDefIndex: 4310
part_005.txt	7784	public class BattleCharacterAnimatorModel // TypeDefIndex: 4311
part_005.txt	7831	public class BattleCharacterModel // TypeDefIndex: 4312
part_005.txt	8609	public class BackupInventoryPoliceBadgesModel // TypeDefIndex: 4314
part_005.txt	9045	public class BattleCharacterAmmoModel : IAmmoModel // TypeDefIndex: 4328
part_005.txt	9066	public class InventorySlotAmmoModel : IAmmoModel // TypeDefIndex: 4330
part_005.txt	10061	public class CheatSetHelicopterSuspensionSettingsOverrideMessage : CheatSetVehicleSuspensionSettingsOverrideMessage // TypeDefIndex: 4432
part_005.txt	10170	public class CheatSpawnHelicopterMessage : CheatSpawnVehicleMessage // TypeDefIndex: 4459
part_005.txt	10608	public class SpawnHelicopterMessage : SpawnVehicleMessage // TypeDefIndex: 4535
part_005.txt	10653	public class GarageAddHelicopterMessage : GarageVehicleInventoryMessage<PlotHelicopterSlotDescription> // TypeDefIndex: 4567
part_005.txt	10670	public class GarageRemoveHelicopterMessage : GarageVehicleInventoryMessage<PlotHelicopterSlotDescription> // TypeDefIndex: 4569
part_005.txt	10687	public class GarageSwapHelicoptersMessage : GarageSwapVehiclesMessage<PlotHelicopterSlotDescription> // TypeDefIndex: 4571
part_005.txt	10704	public class GarageSwapPlotHelicopterWithInventoryMessage : GarageSwapPlotVehicleWithInventoryMessage<PlotHelicopterSlotDescription> // TypeDefIndex: 4573
part_005.txt	10721	public class GarageUnsetHelicopterMessage : GarageUnsetVehicleMessage<PlotHelicopterSlotDescription> // TypeDefIndex: 4577
part_005.txt	10993	public class InventoryUnloadAmmoMessage : UnloadAmmoMessage // TypeDefIndex: 4646
part_005.txt	11440	public static class InventoryEntityIds // TypeDefIndex: 4794
part_005.txt	11695	public class ExternalInventoryItemActionModel : IItemActionModel // TypeDefIndex: 4812
part_005.txt	11769	public class InventoryItemActionModel : IItemActionModel // TypeDefIndex: 4814
part_005.txt	11953	public static class InventoryMaskModel // TypeDefIndex: 4817
part_005.txt	11970	public struct CharacterLaunderingInventoryItemsSearchSource // TypeDefIndex: 4821
part_005.txt	11982	public struct InventoryModelInventoryItemsSearchSource // TypeDefIndex: 4822
part_005.txt	12064	public class BattleCharacterCommonData : CompositeData // TypeDefIndex: 4894
part_005.txt	12531	public class BattleCharacterData : CompositeData // TypeDefIndex: 4895
part_005.txt	12573	private sealed class BattleCharacterPrivateData.<>c // TypeDefIndex: 4896
part_005.txt	12595	public class BattleCharacterPrivateData : CompositeData // TypeDefIndex: 4897
part_005.txt	13006	public class BattleCharacterPublicData : CompositeData // TypeDefIndex: 4898
part_005.txt	13060	public class BattleCharacterSlotData : CompositeData // TypeDefIndex: 4899
part_005.txt	13161	public class BattleEntityIdData : IntData // TypeDefIndex: 4901
part_005.txt	13250	public class BuyerEntityInventoryData : CompositeData // TypeDefIndex: 4916
part_005.txt	13269	public class CameraData : CompositeData // TypeDefIndex: 4917
part_005.txt	13411	public class CharacterSpawnedVehicleData : CompositeData // TypeDefIndex: 4930
part_005.txt	13559	private sealed class ClanBattleTeamData.<>c // TypeDefIndex: 4933
part_005.txt	13577	public class ClanBattleTeamData : CompositeData // TypeDefIndex: 4934
part_005.txt	13624	public class ContainerEntityInventoryData : CompositeData // TypeDefIndex: 4943
part_005.txt	13683	public class CopRewardBoxInventoryData : CompositeData // TypeDefIndex: 4945
part_005.txt	13840	public class LootEntityInventoryData : CompositeData // TypeDefIndex: 4984
part_005.txt	14687	public class PlotHelicopterData : PlotVehicleData<HelicopterDescription> // TypeDefIndex: 5002
part_005.txt	14971	public class VehicleLootEntityInventoryData : CompositeData // TypeDefIndex: 5053
part_005.txt	15058	private sealed class PlayerVehiclesData.<>c__DisplayClass0_0 // TypeDefIndex: 5059
part_005.txt	15076	public class PlayerVehiclesData : CompositeData // TypeDefIndex: 5060
part_005.txt	15116	public class PlotCarTrunkEntityData : PlotVehicleTrunkEntityData // TypeDefIndex: 5061
part_005.txt	15127	public class PlotHelicopterTrunkEntityData : PlotVehicleTrunkEntityData // TypeDefIndex: 5062
part_005.txt	15138	public abstract class PlotVehicleTrunkEntityData : CompositeData // TypeDefIndex: 5063
part_005.txt	15195	public abstract class VehicleEntityTrunkData : CompositeData // TypeDefIndex: 5064
part_005.txt	15263	public class DatabaseHelicopterSlotData : DatabaseVehicleSlotData<HelicopterDescription> // TypeDefIndex: 5103
part_005.txt	15271	private sealed class BuilderLootEntityInventoryData.<>c // TypeDefIndex: 5119
part_005.txt	15293	public class BuilderLootEntityInventoryData : CompositeData // TypeDefIndex: 5120
part_005.txt	16698	public class HelicopterEntityTrunkData : VehicleEntityTrunkData // TypeDefIndex: 5247
part_005.txt	16725	private sealed class FurnitureLootEntityInventoryData.<>c // TypeDefIndex: 5250
part_005.txt	16747	public class FurnitureLootEntityInventoryData : CompositeData // TypeDefIndex: 5251
part_005.txt	16992	public class ClanBattleCharacterPositionData : CompositeData // TypeDefIndex: 5265
part_005.txt	17034	private sealed class ClanBattleTeamPositionsData.<>c__DisplayClass0_0 // TypeDefIndex: 5268
part_005.txt	17048	public class ClanBattleTeamPositionsData : ReferenceMapData<ClanBattleMemberSlotDescription, ClanBattleCharacterPositionData> // TypeDefIndex: 5269
part_005.txt	17064	public class CarEntityTrunkData : VehicleEntityTrunkData // TypeDefIndex: 5306
part_006.txt	525	public struct AspectChangeController.TransformState // TypeDefIndex: 5509
part_006.txt	533	public struct AspectChangeController.VirtualCameraState // TypeDefIndex: 5510
part_006.txt	661	public class BattleCharacterViewsBlock : IDisposable // TypeDefIndex: 5514
part_006.txt	5871	private sealed class BattleUpdater.<>c__DisplayClass125_1.<<-ctor>g__GetBattleCharacters|3>d : IEnumerable<BattleCharacterModel>, IEnumerable, IEnumerator<BattleCharacterModel>, IEnumerator, IDisposable // TypeDefIndex: 5554
part_006.txt	6204	public class CameraSettingsView : MonoBehaviour // TypeDefIndex: 5562
part_006.txt	6240	public class CharacterInVehiclesModel // TypeDefIndex: 5564
part_006.txt	6529	private sealed class ClanBattleTeamCacheUpdater.<>c // TypeDefIndex: 5569
part_006.txt	6551	public class ClanBattleTeamCacheUpdater : IUpdater // TypeDefIndex: 5570
part_006.txt	6581	public class ClanBattleTeamMembersModel // TypeDefIndex: 5571
part_006.txt	6597	public class ClanBattleTeamsCacheModel // TypeDefIndex: 5572
part_006.txt	6642	public class ClientClanBattleCharacterTeamModel : IClanBattleCharacterTeamModel // TypeDefIndex: 5573
part_006.txt	6657	public class DebugPlayerBattleCharacterStaminaViewUpdater : IUpdater // TypeDefIndex: 5576
part_006.txt	6786	public class DisableBattleCameraUpdater : IUpdater // TypeDefIndex: 5586
part_006.txt	6811	public class IsPlayerInVehicleLODRule : LODRule // TypeDefIndex: 5589
part_006.txt	6899	public class PlayerCameraViewDescriptions : ScriptableObject, ISerializationCallbackReceiver // TypeDefIndex: 5598
part_006.txt	7161	public class CameraEntityView : MonoBehaviour // TypeDefIndex: 5601
part_006.txt	7269	public class FullscreenMapCameraUpdater : IUpdater // TypeDefIndex: 5611
part_006.txt	8185	public class MapCameraUpdater : IUpdater // TypeDefIndex: 5632
part_006.txt	8544	public class ProlongedInteractionDialogModel : ScreenModel // TypeDefIndex: 5653
part_006.txt	9934	public class VehicleOwnersModel // TypeDefIndex: 5711
part_006.txt	12697	public class BattleCharacterStaminaSoundUpdater : IUpdater // TypeDefIndex: 5883
part_006.txt	13210	public class AmmoBarView : BaseHealthBarView // TypeDefIndex: 5946
part_006.txt	13475	public class CargoInventorySlotContainerModel // TypeDefIndex: 5992
part_006.txt	13585	public class TraderInventoryModel : IInventoryModel // TypeDefIndex: 6014
part_006.txt	13656	public class TraderSlotsModel : ReadOnlyDictionaryModel<InventorySlotDescription, IInventorySlotModel>, IInventorySlotsModel, IReadOnlyDictionaryModel<InventorySlotDescription, IInventorySlotModel>, IReadOnlyDictionary<InventorySlotDescription, IInventorySlotModel>, IEnumerable<KeyValuePair<InventorySlotDescription, IInventorySlotModel>>, IEnumerable, IReadOnlyCollection<KeyValuePair<InventorySlotDescription, IInventorySlotModel>> // TypeDefIndex: 6016
part_006.txt	13717	public class BattleTooltipMiniContext.InventoryItem : TooltipMiniContext, IEquatable<BattleTooltipMiniContext.InventoryItem> // TypeDefIndex: 6018
part_006.txt	14199	public class BattleCharacterSexSoundEnumViewDescriptions : EnumViewDescriptions<CharacterSexSoundViewDescription> // TypeDefIndex: 6062
part_006.txt	15270	public class BattleSkinCenterRequestingVehicleTabModelUpdater : IUpdater // TypeDefIndex: 6076
part_006.txt	16777	public class PlayerActiveCameraUpdater : IUpdater // TypeDefIndex: 6306
part_006.txt	16815	public class PlayerCameraTypeModel // TypeDefIndex: 6307
part_006.txt	17021	public class CharactersInVehiclesModelUpdater : IUpdater // TypeDefIndex: 6323
part_006.txt	17190	public struct PhysicsDebugBattleCharacterGroundAndWaterCheckBySphereCastView // TypeDefIndex: 6344
part_006.txt	17235	public struct PhysicsDebugBattleCharacterHeightAboveWaterView // TypeDefIndex: 6345
part_006.txt	17274	public class PhysicsDebugBattleCharacterView : MonoBehaviour // TypeDefIndex: 6346
part_006.txt	17325	public struct PhysicsDebugBattleCharacterWaterCheckByCollisionsView // TypeDefIndex: 6347
part_006.txt	17350	public struct PhysicsDebugBattleCharacterWaterView // TypeDefIndex: 6348
part_007.txt	273	public class BattleObserverCameraUpdater : IUpdater // TypeDefIndex: 6383
part_007.txt	2016	public class CameraPingMarkerUpdater : UpdaterPoolItem, IStoppedUpdater // TypeDefIndex: 6510
part_007.txt	2363	public sealed class Marker3DVehicleModel : Marker3DModel // TypeDefIndex: 6556
part_007.txt	2741	public class VehicleMapMarkerModel : MovableMapMarkerModel, IUserColorTypeMarkerModel // TypeDefIndex: 6595
part_007.txt	3241	public class InteractAreasNearPlayerModel // TypeDefIndex: 6703
part_007.txt	3300	public class RefreshDynamicInteractAreaPositionUpdater : IDisposableUpdater, IUpdater, IDisposable // TypeDefIndex: 6714
part_007.txt	3323	public class InteractAreasResultModel // TypeDefIndex: 6731
part_007.txt	3438	public class TransformPositionModel : IPositionModel // TypeDefIndex: 6752
part_007.txt	4242	public class InventoryDragAndDropModelUpdater : UpdaterPoolItem, IUpdater // TypeDefIndex: 6822
part_007.txt	4768	public class ChangedSlotInventoryModelUpdater : UpdaterPoolItem, IUpdater // TypeDefIndex: 6878
part_007.txt	4794	public class ChangedSlotsInventoryModelUpdater : UpdaterPoolItem, IUpdater // TypeDefIndex: 6879
part_007.txt	4818	public class GroupsInventoryItemsModelUpdater : IUpdater // TypeDefIndex: 6884
part_007.txt	4849	public class CurrentInventoryModel.Inventory : CurrentInventoryModel, CurrentInventoryModel.IInventory, IEquatable<CurrentInventoryModel.Inventory> // TypeDefIndex: 6911
part_007.txt	4932	public class CurrentInventoryModel.Trunk : CurrentInventoryModel, CurrentInventoryModel.IExternal, CurrentInventoryModel.IInventory, IEquatable<CurrentInventoryModel.Trunk> // TypeDefIndex: 6912
part_007.txt	5044	public class CurrentInventoryModel.VehicleLoot : CurrentInventoryModel, CurrentInventoryModel.IExternal, CurrentInventoryModel.IInventory, IEquatable<CurrentInventoryModel.VehicleLoot> // TypeDefIndex: 6913
part_007.txt	5149	public class CurrentInventoryModel.StorageBox : CurrentInventoryModel, CurrentInventoryModel.IExternal, CurrentInventoryModel.IInventory, IEquatable<CurrentInventoryModel.StorageBox> // TypeDefIndex: 6914
part_007.txt	5254	public class CurrentInventoryModel.Shelving : CurrentInventoryModel, CurrentInventoryModel.IExternal, IEquatable<CurrentInventoryModel.Shelving> // TypeDefIndex: 6915
part_007.txt	5332	public class CurrentInventoryModel.MoneyWorkbench : CurrentInventoryModel, CurrentInventoryModel.IExternal, IEquatable<CurrentInventoryModel.MoneyWorkbench> // TypeDefIndex: 6916
part_007.txt	5410	public class CurrentInventoryModel.Loot : CurrentInventoryModel, CurrentInventoryModel.IExternal, CurrentInventoryModel.IInventory, IEquatable<CurrentInventoryModel.Loot> // TypeDefIndex: 6917
part_007.txt	5515	public class CurrentInventoryModel.CarBench : CurrentInventoryModel, CurrentInventoryModel.IExternal, IEquatable<CurrentInventoryModel.CarBench> // TypeDefIndex: 6918
part_007.txt	5593	public class CurrentInventoryModel.HelicopterBench : CurrentInventoryModel, CurrentInventoryModel.IExternal, IEquatable<CurrentInventoryModel.HelicopterBench> // TypeDefIndex: 6919
part_007.txt	5671	public class CurrentInventoryModel.Builder : CurrentInventoryModel, CurrentInventoryModel.IExternal, IEquatable<CurrentInventoryModel.Builder> // TypeDefIndex: 6920
part_007.txt	5749	public class CurrentInventoryModel.Hood : CurrentInventoryModel, CurrentInventoryModel.IExternal, IEquatable<CurrentInventoryModel.Hood> // TypeDefIndex: 6921
part_007.txt	5827	public class CurrentInventoryModel.TrunkUpgrades : CurrentInventoryModel, CurrentInventoryModel.IExternal, IEquatable<CurrentInventoryModel.TrunkUpgrades> // TypeDefIndex: 6922
part_007.txt	5905	public class CurrentInventoryModel.PlotContainer : CurrentInventoryModel, CurrentInventoryModel.IExternal, CurrentInventoryModel.IInventory, IEquatable<CurrentInventoryModel.PlotContainer> // TypeDefIndex: 6923
part_007.txt	6010	public class CurrentInventoryModel.Undercarriage : CurrentInventoryModel, CurrentInventoryModel.IExternal, IEquatable<CurrentInventoryModel.Undercarriage> // TypeDefIndex: 6924
part_007.txt	6088	public class CurrentInventoryModel.Buyer : CurrentInventoryModel, CurrentInventoryModel.IExternal, CurrentInventoryModel.IInventory, IEquatable<CurrentInventoryModel.Buyer> // TypeDefIndex: 6925
part_007.txt	6177	public class CurrentInventoryModel.CopSalary : CurrentInventoryModel, CurrentInventoryModel.IExternal, CurrentInventoryModel.IInventory, IEquatable<CurrentInventoryModel.CopSalary> // TypeDefIndex: 6926
part_007.txt	6282	public class CurrentInventoryModel.PersonalRepository : CurrentInventoryModel, CurrentInventoryModel.IExternal, CurrentInventoryModel.IInventory, IEquatable<CurrentInventoryModel.PersonalRepository> // TypeDefIndex: 6927
part_007.txt	6376	public class CurrentInventoryModel.PoliceBadgeRepository : CurrentInventoryModel, CurrentInventoryModel.IExternal, CurrentInventoryModel.IInventory, IEquatable<CurrentInventoryModel.PoliceBadgeRepository> // TypeDefIndex: 6928
part_007.txt	6470	public class CurrentInventoryModel.Trader : CurrentInventoryModel, CurrentInventoryModel.IExternal, CurrentInventoryModel.IInventory, IEquatable<CurrentInventoryModel.Trader> // TypeDefIndex: 6929
part_007.txt	6563	public class CurrentInventoryModel.CollectionTable : CurrentInventoryModel, CurrentInventoryModel.IExternal, CurrentInventoryModel.IInventory, IEquatable<CurrentInventoryModel.CollectionTable> // TypeDefIndex: 6930
part_007.txt	6656	public class CurrentInventoryModel.PlotLoot : CurrentInventoryModel, CurrentInventoryModel.IExternal, IEquatable<CurrentInventoryModel.PlotLoot> // TypeDefIndex: 6931
part_007.txt	6741	public class CurrentInventoryModel.RouletteInventory : CurrentInventoryModel, CurrentInventoryModel.IExternal, IEquatable<CurrentInventoryModel.RouletteInventory> // TypeDefIndex: 6932
part_007.txt	6819	public abstract class CurrentInventoryModel : IEquatable<CurrentInventoryModel> // TypeDefIndex: 6933
part_007.txt	6911	public class ExternalInventoryCloseOnLostBattleEntityUpdater : UpdaterPoolItem, IUpdater // TypeDefIndex: 6936
part_007.txt	6936	public class ExternalInventoryCloseOnLostWorldEntityUpdater<T> : UpdaterPoolItem, IUpdater // TypeDefIndex: 6937
part_007.txt	6993	public class InventoryDialogModel : ScreenModel // TypeDefIndex: 6941
part_007.txt	7121	public class InventoryDragAndDropModel // TypeDefIndex: 6966
part_007.txt	7275	public class InventoryDragShadowValidModelUpdater : UpdaterPoolItem, IUpdater // TypeDefIndex: 6968
part_007.txt	7519	public class CopSalaryItemMoveContext : IInventoryItemMoveContext, IItemMoveContext // TypeDefIndex: 7022
part_007.txt	7803	public class ChangedSlotsInventoryModel // TypeDefIndex: 7060
part_007.txt	7924	public class GroupsInventoryItemsModel // TypeDefIndex: 7064
part_007.txt	8081	public class InventoryDialogTabsModel // TypeDefIndex: 7068
part_007.txt	8113	public class InventoryModels // TypeDefIndex: 7071
part_007.txt	8303	public static class OpenInventoryModel // TypeDefIndex: 7074
part_007.txt	8338	public class InventorySelectedModel // TypeDefIndex: 7082
part_007.txt	8484	public class ResetLaptopDialogByExitTeamUpdater : IUpdater // TypeDefIndex: 7113
part_007.txt	8697	public class VehicleRestrictedCellsModelUpdater : RestrictedCellsModelUpdater // TypeDefIndex: 7140
part_007.txt	8717	public class InventoryProgressItemModel // TypeDefIndex: 7141
part_007.txt	8792	public class InventoryProgressItemModelUpdater : IUpdater // TypeDefIndex: 7143
part_007.txt	8818	public class InventoryProgressWeaponUpdater : IUpdater // TypeDefIndex: 7148
part_007.txt	8842	public sealed class CargoInventoryPaginatorModel : InventoryPaginatorModel // TypeDefIndex: 7149
part_007.txt	8866	public class CargoInventoryPaginatorModelUpdater : UpdaterPoolItem, IUpdater // TypeDefIndex: 7150
part_007.txt	8894	public abstract class InventoryPaginatorModel : IPaginatorModel // TypeDefIndex: 7153
part_007.txt	8947	public sealed class ItemInventoryPaginatorModel : InventoryPaginatorModel // TypeDefIndex: 7154
part_007.txt	8977	public class ItemInventoryPaginatorModelUpdater : UpdaterPoolItem, IUpdater // TypeDefIndex: 7155
part_007.txt	9140	public class DummyInventoryItemModel : IInventoryItemModel // TypeDefIndex: 7162
part_007.txt	9167	public class DummyInventoryModel : IInventoryModel // TypeDefIndex: 7163
part_007.txt	9225	public class DummyInventorySlotModel : IInventorySlotModel // TypeDefIndex: 7164
part_007.txt	9285	private sealed class DummyInventorySlotsModel.<>c // TypeDefIndex: 7165
part_007.txt	9303	public class DummyInventorySlotsModel : ReadOnlyDictionaryModel<InventorySlotDescription, IInventorySlotModel>, IInventorySlotsModel, IReadOnlyDictionaryModel<InventorySlotDescription, IInventorySlotModel>, IReadOnlyDictionary<InventorySlotDescription, IInventorySlotModel>, IEnumerable<KeyValuePair<InventorySlotDescription, IInventorySlotModel>>, IEnumerable, IReadOnlyCollection<KeyValuePair<InventorySlotDescription, IInventorySlotModel>> // TypeDefIndex: 7166
part_007.txt	9317	public class DummyInventoryStackModel : IInventoryStackModel // TypeDefIndex: 7167
part_007.txt	9562	public class InventoryItemAmmoMaxUpdater : IUpdater // TypeDefIndex: 7202
part_007.txt	9582	public class InventoryItemAmmoMaxView : MonoBehaviour, IItemSelectedView // TypeDefIndex: 7203
part_007.txt	9619	public class InventoryItemAmmoView : MonoBehaviour, IItemEnoughMoneyView // TypeDefIndex: 7204
part_007.txt	9655	public class InventoryTraderAmmoStackCountUpdater : UpdaterPoolItem, IUpdater // TypeDefIndex: 7214
part_007.txt	9715	public class DialogInteractionSoundModel // TypeDefIndex: 7219
part_007.txt	10605	public class CharacterHideObjectInteractionUpdater : IUpdater // TypeDefIndex: 7324
part_007.txt	10658	public class HideObjectCameraUpdater : IUpdater // TypeDefIndex: 7328
part_007.txt	10727	public class GrenadeCameraShakingModel // TypeDefIndex: 7334
part_007.txt	10772	public class GrenadeCameraShakingModelUpdater : IUpdater // TypeDefIndex: 7335
part_007.txt	11115	public class WeaponShotCameraViewDescription : ScriptableObject // TypeDefIndex: 7363
part_007.txt	12126	public static class BattleCameraRules // TypeDefIndex: 7377
part_007.txt	12134	public class BattleCameraUpdater : IUpdater // TypeDefIndex: 7378
part_007.txt	12256	public class CameraBrainUpdater : IUpdater // TypeDefIndex: 7389
part_007.txt	12444	public class CopVehicleEntityMarkerUpdater : IUpdater // TypeDefIndex: 7397
part_007.txt	12611	public class SideMenuButtonsInteractionModelUpdater : IUpdater // TypeDefIndex: 7427
part_007.txt	12626	public class BattleSimpleInventoryTooltipContextAdapter : SimpleInventoryTooltipContextAdapter // TypeDefIndex: 7434
part_007.txt	12890	public class VehicleMapPositionUpdater : IUpdater // TypeDefIndex: 7448
part_007.txt	13174	public class CopVehicleEntityMarkerModel : EntityMarkerModel // TypeDefIndex: 7463
part_007.txt	13273	public class CarCameraSettings // TypeDefIndex: 7479
part_007.txt	13534	public class VehicleStatsModel // TypeDefIndex: 7518
part_007.txt	13568	public class VehicleAxleClientModel // TypeDefIndex: 7520
part_007.txt	13646	public abstract class VehicleClientModel // TypeDefIndex: 7521
part_007.txt	13711	public class VehiclePhysicsDataModel // TypeDefIndex: 7522
part_007.txt	13727	public class VehicleSuspensionLimitCollisionModel // TypeDefIndex: 7523
part_007.txt	13739	public class VehiclesClientModel // TypeDefIndex: 7524
part_007.txt	13769	public class VehicleLootClientModel // TypeDefIndex: 7528
part_007.txt	13809	public class VehicleLootModelUpdater : UpdaterPoolItem, IUpdater // TypeDefIndex: 7530
part_007.txt	13834	public class VehicleLootPositionViewUpdater : UpdaterPoolItem, IUpdater // TypeDefIndex: 7531
part_007.txt	14392	public class CameraViewDescriptions : ScriptableObject, ISerializationCallbackReceiver // TypeDefIndex: 7595
part_007.txt	14777	public class VehicleBenchItemActionModel : IItemActionModel // TypeDefIndex: 7655
part_007.txt	14834	public class VehicleInventoryItemModel : IInventoryItemModel // TypeDefIndex: 7656
part_007.txt	14981	public class PlotPresentationCameraUpdater : IUpdater // TypeDefIndex: 7721
part_007.txt	15099	private class CharacterInVehicleAnimationUpdater.MissingVehicleReport // TypeDefIndex: 7732
part_007.txt	15147	public class CharacterInVehicleAnimationUpdater : IUpdater // TypeDefIndex: 7733
part_007.txt	15176	public class DisableCameraCollisionWithPlayerVehicleUpdater : IUpdater // TypeDefIndex: 7734
part_007.txt	15199	private sealed class PlayerVehicleMapMarkerUpdater.<>c // TypeDefIndex: 7735
part_007.txt	15217	public class PlayerVehicleMapMarkerUpdater : IUpdater // TypeDefIndex: 7736
part_007.txt	15246	public class VehicleCollisionsWithBreakableCollidersModelUpdater : IUpdater // TypeDefIndex: 7741
part_007.txt	15279	public class CharacterInCarAnimationModel : ICharacterInVehicleAnimationModel // TypeDefIndex: 7742
part_007.txt	15315	public class CharacterInHelicopterAnimationModel : ICharacterInVehicleAnimationModel // TypeDefIndex: 7743
part_007.txt	15530	public class CharacterHealthRegenPanelUpdater : IUpdater // TypeDefIndex: 7756
part_007.txt	15582	public class CharacterProlongedInteractionSoundUpdater : LODUpdater // TypeDefIndex: 7758
part_007.txt	15751	public class PlayerAimingCameraWeightUpdater : IUpdater // TypeDefIndex: 7769
part_007.txt	15772	public class PlayerCameraModelUpdater : IUpdater // TypeDefIndex: 7770
part_007.txt	15849	public class PlayerFollowVehicleCameraPositionUpdater : IUpdater // TypeDefIndex: 7774
part_007.txt	16369	internal class TalkCameraFadeUpdater : IUpdater // TypeDefIndex: 7808
part_007.txt	16506	public class PlayerCameraShotAnimationUpdater : IUpdater // TypeDefIndex: 7826
part_007.txt	16567	public class LimitCameraAngleUpdater : IUpdater // TypeDefIndex: 7829
part_007.txt	16591	public class PlayerDesiredYawInVehicleUpdater : IUpdater // TypeDefIndex: 7830
part_007.txt	16860	public class InventoryShadowAreaModel // TypeDefIndex: 7872
part_007.txt	16965	public class MapTransformModel : IPositionModel, IRotationModel // TypeDefIndex: 7874
part_007.txt	17042	public class PlayerCameraModel // TypeDefIndex: 7875
part_007.txt	17076	public class PlayerDelayInputVehicleLeaveModel // TypeDefIndex: 7876
part_007.txt	17149	public class CarLandingCameraShakeModel // TypeDefIndex: 7879
part_007.txt	17172	public class CarLandingCameraShakeUpdater : IUpdater // TypeDefIndex: 7880
part_007.txt	17242	public class BattleCameraModel // TypeDefIndex: 7887
part_007.txt	17338	public class BattleCameraModelUpdater : IUpdater // TypeDefIndex: 7888
part_007.txt	17354	public class CameraAnimationUpdater : IUpdater // TypeDefIndex: 7889
part_007.txt	18223	public class CameraBattleAssistanceTargetUpdater : UpdaterPoolItem, IStoppedUpdater // TypeDefIndex: 7908
part_007.txt	19569	public class KinematicObjectsControllerEntityTransformViewUpdater : IStoppedUpdater // TypeDefIndex: 7987
part_008.txt	1097	public class DisableDoorCollisionVsCameraDuringAnimationUpdater : IStoppedUpdater // TypeDefIndex: 8083
part_008.txt	1412	public class DeferredOpenEntity.StorageBox : DeferredOpenEntity, IEquatable<DeferredOpenEntity.StorageBox> // TypeDefIndex: 8092
part_008.txt	1766	public class CarCameraNoiseEffectUpdater : IUpdater // TypeDefIndex: 8129
part_008.txt	1845	public class CarCameraAccelerationEffectUpdater : IUpdater // TypeDefIndex: 8134
part_008.txt	1877	public class CarCameraAccelerationWeightSpeedUpdater : IUpdater // TypeDefIndex: 8135
part_008.txt	2093	public class CarUpgradeHoldersInteractPositionModelUpdater : IUpdater // TypeDefIndex: 8157
part_008.txt	2417	public class GrenadeExplosionCameraEffectUpdater : IUpdater // TypeDefIndex: 8173
part_008.txt	2446	public class VehicleTrunkPositionUpdater : LODUpdater // TypeDefIndex: 8177
part_008.txt	2732	public class CarInventoryModel // TypeDefIndex: 8200
part_008.txt	3042	public class CarCameraSpringUpdater : IUpdater // TypeDefIndex: 8209
part_008.txt	3138	public class BuyerInventoryEntityModel : EntityModel // TypeDefIndex: 8216
part_008.txt	3176	public class BuilderLootInventoryEntityModel : EntityModel // TypeDefIndex: 8222
part_008.txt	3901	public class InventoryBadgesModel // TypeDefIndex: 8250
part_008.txt	4146	public class CameraZoneTriggerUpdater : UpdaterPoolItem, IStoppedUpdater // TypeDefIndex: 8283
part_008.txt	4362	public class CameraZoneTriggerModel // TypeDefIndex: 8306
part_008.txt	5526	private struct CharacterProlongedInteractionTargetSoundUpdater.SoundData // TypeDefIndex: 8377
part_008.txt	5537	public class CharacterProlongedInteractionTargetSoundUpdater : LODUpdater // TypeDefIndex: 8379
part_008.txt	5754	private sealed class CommonBattleCharacterEntityViewUpdater.<>c__DisplayClass1_0 // TypeDefIndex: 8387
part_008.txt	5783	private sealed class CommonBattleCharacterEntityViewUpdater.<>c__DisplayClass1_1 // TypeDefIndex: 8388
part_008.txt	5801	private sealed class CommonBattleCharacterEntityViewUpdater.<>c__DisplayClass1_2 // TypeDefIndex: 8389
part_008.txt	5819	public class CommonBattleCharacterEntityViewUpdater : IUpdater // TypeDefIndex: 8390
part_008.txt	6227	public class BattleCharacterBurstingModel // TypeDefIndex: 8410
part_008.txt	6368	public class BattleCharacterBulletTrailVfxUpdater : IUpdater // TypeDefIndex: 8413
part_008.txt	6396	public class BattleCharacterFireModelUpdater : IUpdater // TypeDefIndex: 8414
part_008.txt	6984	public class CharacterInVehicleIKUpdater : IUpdater // TypeDefIndex: 8442
part_008.txt	7013	public class CharacterWarpInVehicleModelUpdater : IUpdater // TypeDefIndex: 8443
part_008.txt	7334	public class BattleCharacterCustomizationView : MonoBehaviour, ISharedMaterialsProvider // TypeDefIndex: 8457
part_008.txt	7817	public class VehicleEntityView : MonoBehaviour // TypeDefIndex: 8487
part_008.txt	8022	public class PlayerVehicleSpawnersUpdater : IUpdater // TypeDefIndex: 8492
part_008.txt	8039	public class VehicleSpawnerEntityMarkerUpdater : IUpdater // TypeDefIndex: 8493
part_008.txt	8056	public class VehicleLootEntityModel : EntityModel // TypeDefIndex: 8501
part_008.txt	8076	public class VehicleLootInventoryEntityModel : EntityModel // TypeDefIndex: 8502
part_008.txt	8095	public class VehicleModuleInventoryEntityModel : EntityModel // TypeDefIndex: 8507
part_008.txt	8103	public class StorageBoxInventoryModelUpdater : IUpdater // TypeDefIndex: 8514
part_008.txt	8118	public class StorageBoxInventoryEntityModel : EntityModel // TypeDefIndex: 8519
part_008.txt	8529	public class PlotVehicleTrunkEntityModel : EntityModel // TypeDefIndex: 8597
part_008.txt	8588	public class PlotContainerInventoryEntityModel : EntityModel // TypeDefIndex: 8599
part_008.txt	8628	public class PlotContainerInventoryModelUpdater : IUpdater // TypeDefIndex: 8605
part_008.txt	8643	public class CarBenchSlotModel : IVehicleBenchSlotModel, IItemSlotModel // TypeDefIndex: 8613
part_008.txt	8793	public class HelicopterBenchTargetActions : IPlotInteractiveActions // TypeDefIndex: 8620
part_008.txt	8876	public class HelicopterBenchSlotModel : IVehicleBenchSlotModel, IItemSlotModel // TypeDefIndex: 8622
part_008.txt	9030	public class VehicleBenchSlotModelUpdater : UpdaterPoolItem, IUpdater // TypeDefIndex: 8640
part_008.txt	9962	public class PlayerInVehicleModel // TypeDefIndex: 8713
part_008.txt	10186	public class CameraArmedUpdater : IUpdater // TypeDefIndex: 8724
part_008.txt	10377	public class InVehicleCharacterVisibleUpdater : IUpdater // TypeDefIndex: 8733
part_008.txt	10547	public class PlayerCameraTripodUpdater : IUpdater // TypeDefIndex: 8741
part_008.txt	10798	public class PlayerFollowCameraPositionUpdater : IUpdater // TypeDefIndex: 8752
part_008.txt	10816	public class PlayerHealthPanelUpdater : IUpdater // TypeDefIndex: 8753
part_008.txt	10839	public class PlayerHealthVignetteUpdater : IUpdater // TypeDefIndex: 8754
part_008.txt	10988	private sealed class PlayerVisibleDistanceCameraUpdater.<>c__DisplayClass18_0 // TypeDefIndex: 8762
part_008.txt	11003	public class PlayerVisibleDistanceCameraUpdater : IUpdater // TypeDefIndex: 8763
part_008.txt	11078	public class SprintCameraShakeUpdater : IUpdater // TypeDefIndex: 8768
part_008.txt	11107	public class TouchThirdPersonCarCameraRotationUpdater : IUpdater // TypeDefIndex: 8770
part_008.txt	11273	public class PlayerWeaponCameraUpdater : IUpdater // TypeDefIndex: 8785
part_008.txt	12090	public class DebugPlayerInventoryUpdater : IUpdater // TypeDefIndex: 8821
part_008.txt	12438	public class LootInventoryEntityModel : EntityModel // TypeDefIndex: 8856
part_008.txt	13745	public class HelicopterAxleClientModel : VehicleAxleClientModel // TypeDefIndex: 8887
part_008.txt	13772	public class HelicopterClientModel : VehicleClientModel // TypeDefIndex: 8889
part_008.txt	13911	public class FurnitureLootInventoryEntityModel : EntityModel // TypeDefIndex: 8895
part_008.txt	14479	public class ContainerInventoryEntityModel : EntityModel // TypeDefIndex: 8930
part_008.txt	14725	public class CargoOpenWorkbenchSlotInventoryEntityModel : EntityModel // TypeDefIndex: 8979
part_008.txt	14864	public class VehicleTrunkEntityModel : EntityModel // TypeDefIndex: 8994
part_008.txt	14911	public class CarClientModel : VehicleClientModel // TypeDefIndex: 8997
part_008.txt	15310	public class CarAxleClientModel : VehicleAxleClientModel // TypeDefIndex: 9013
part_008.txt	15533	public class CarWheelTransformEntityModelUpdater : LODUpdater // TypeDefIndex: 9015
part_008.txt	15561	public class CameraDetectSoundUpdater : UpdaterPoolItem, IStoppedUpdater // TypeDefIndex: 9016
part_008.txt	15597	public class CameraDetectUpdater : UpdaterPoolItem, IStoppedUpdater // TypeDefIndex: 9017
part_008.txt	15637	public class CameraStateUpdater : UpdaterPoolItem, IStoppedUpdater // TypeDefIndex: 9018
part_008.txt	15672	public class CameraViewsUpdater : UpdaterPoolItem, IStoppedUpdater // TypeDefIndex: 9019
part_008.txt	16086	private struct BattleCharacterTargetActions.<SendAcceptBribeMessage>d__17 : IAsyncStateMachine // TypeDefIndex: 9049
part_008.txt	16104	public class BattleCharacterTargetActions // TypeDefIndex: 9050
part_008.txt	16207	public class BattleCharacterViewDescription : ScriptableObject, ISerializationCallbackReceiver // TypeDefIndex: 9051
part_008.txt	17239	public class BattleCharacterClientModel : CharacterClientModel // TypeDefIndex: 9055
part_008.txt	17265	public class BattleCharacterEntityModel : EntityModel // TypeDefIndex: 9056
part_008.txt	17307	public class BattleCharacterVisibleModel // TypeDefIndex: 9057
part_008.txt	17661	public class BattleCharacterControllerColliderUpdater : IUpdater // TypeDefIndex: 9062
part_008.txt	17679	public class BattleCharacterControllerRigidBodyEnabledUpdater : IUpdater // TypeDefIndex: 9063
part_008.txt	17697	public class BattleCharacterEntityModelUpdater : IUpdater // TypeDefIndex: 9064
part_008.txt	17713	private sealed class BattleCharacterEntityViewUpdater.<>c__DisplayClass1_0 // TypeDefIndex: 9065
part_008.txt	17740	public class BattleCharacterEntityViewUpdater : IUpdater // TypeDefIndex: 9066
part_008.txt	17754	public class BattleCharacterSexEntityViewUpdater : IUpdater // TypeDefIndex: 9067
part_008.txt	17796	public class BattleCharacterTargetProvider : TargetActionsProvider // TypeDefIndex: 9068
part_008.txt	18836	public class BattleCharacterEntityView : MonoBehaviour, IComponentContent // TypeDefIndex: 9096
part_009.txt	792	public class BattleCharacterDebugShotUpdater : IUpdater // TypeDefIndex: 9108
part_009.txt	810	public class BattleCharacterPredictShotUpdater : IUpdater // TypeDefIndex: 9109
part_009.txt	1459	public class BattleCharacterPhysicsPredictionPositionUpdater : IUpdater // TypeDefIndex: 9135
part_009.txt	1587	public class BattleCharacterHitsModel : TickListDataModel<ValueTuple<Vector3, Vector3, WeaponDescription, int, byte, int>> // TypeDefIndex: 9148
part_009.txt	1746	public class BattleCharacterDebugHitsViewUpdater : IUpdater // TypeDefIndex: 9152
part_009.txt	4724	public class KeyboardMouseCopSalaryDialogView : ExternalInventoryDialogView // TypeDefIndex: 9295
part_009.txt	4732	public class TouchCopSalaryDialogView : ExternalInventoryDialogView, IComponentContent // TypeDefIndex: 9296
part_009.txt	4823	public class CollectionInventoryModel : IInventoryModel // TypeDefIndex: 9320
part_009.txt	4872	public class CollectionInventorySlotModel : IInventorySlotModel // TypeDefIndex: 9321
part_009.txt	4939	public class CollectionInventoryStackModel // TypeDefIndex: 9322
part_009.txt	5001	public class CollectionSlotsModel : ReadOnlyDictionaryModel<InventorySlotDescription, IInventorySlotModel>, IInventorySlotsModel, IReadOnlyDictionaryModel<InventorySlotDescription, IInventorySlotModel>, IReadOnlyDictionary<InventorySlotDescription, IInventorySlotModel>, IEnumerable<KeyValuePair<InventorySlotDescription, IInventorySlotModel>>, IEnumerable, IReadOnlyCollection<KeyValuePair<InventorySlotDescription, IInventorySlotModel>> // TypeDefIndex: 9325
part_009.txt	5018	public class ChipsInventoryModel : IInventoryModel // TypeDefIndex: 9328
part_009.txt	5059	public class ChipsInventoryModelUpdater : UpdaterPoolItem, IUpdater // TypeDefIndex: 9329
part_009.txt	5101	public class ChipsSlotsModel : ReadOnlyDictionaryModel<InventorySlotDescription, IInventorySlotModel>, IInventorySlotsModel, IReadOnlyDictionaryModel<InventorySlotDescription, IInventorySlotModel>, IReadOnlyDictionary<InventorySlotDescription, IInventorySlotModel>, IEnumerable<KeyValuePair<InventorySlotDescription, IInventorySlotModel>>, IEnumerable, IReadOnlyCollection<KeyValuePair<InventorySlotDescription, IInventorySlotModel>> // TypeDefIndex: 9331
part_009.txt	5713	public class ClanBattleTeamView : MonoBehaviour // TypeDefIndex: 9363
part_009.txt	5765	private sealed class ClanBattleTeamViewUpdater.<>c // TypeDefIndex: 9364
part_009.txt	5783	public class ClanBattleTeamViewUpdater : IUpdater // TypeDefIndex: 9365
part_009.txt	5831	public class ClanBattleTeamsProgressView : MonoBehaviour // TypeDefIndex: 9366
part_009.txt	5864	public class ClanBattleTeamsProgressViewUpdater : IUpdater // TypeDefIndex: 9367
part_009.txt	5941	public class TeamGroupViewDescription // TypeDefIndex: 9369
part_009.txt	6462	public static class CameraLayersExtensions // TypeDefIndex: 9392
part_009.txt	6973	public class CarCameraView : MonoBehaviour // TypeDefIndex: 9432
part_009.txt	8181	public class StorageBuilderSlotModel : BuilderSlotModel // TypeDefIndex: 9502
part_009.txt	8768	private struct SteamOpsApiClient.<AuthorizeOrder>d__7 : IAsyncStateMachine // TypeDefIndex: 9629
part_009.txt	8788	private struct SteamOpsApiClient.<CreateOrder>d__6 : IAsyncStateMachine // TypeDefIndex: 9630
part_009.txt	8808	private struct SteamOpsApiClient.<Send>d__8 : IAsyncStateMachine // TypeDefIndex: 9631
part_009.txt	8834	private struct SteamOpsApiClient.<StoreInfo>d__5 : IAsyncStateMachine // TypeDefIndex: 9632
part_009.txt	8853	public class SteamOpsApiClient : ISteamOpsApiClient // TypeDefIndex: 9633
part_009.txt	8900	private struct InitializeSteamCloudPlayerPrefsUpdater.<LoadPrefs>d__6 : IAsyncStateMachine // TypeDefIndex: 9643
part_009.txt	8919	public class InitializeSteamCloudPlayerPrefsUpdater : IUpdater // TypeDefIndex: 9644
part_009.txt	8940	public class DisableInputsBySteamOverlayUpdater : IUpdater // TypeDefIndex: 9645
part_009.txt	8956	public class EmptySteamAdapter : ISteamAdapter, IUpdater, IDisposable // TypeDefIndex: 9646
part_009.txt	9039	public class SteamFriend // TypeDefIndex: 9647
part_009.txt	9113	public class SteamModel // TypeDefIndex: 9649
part_009.txt	9206	public class SteamPaymentsAuthorizationProvider : IPaymentsAuthorizationProvider // TypeDefIndex: 9650
part_009.txt	9220	public class SteamworksSteamAdapter : ISteamAdapter, IUpdater, IDisposable // TypeDefIndex: 9651
part_009.txt	9311	public struct SteamTransactionResponse // TypeDefIndex: 9652
part_009.txt	9323	public class SkinCenterRequestingVehicleTabModelUpdater : IUpdater // TypeDefIndex: 9653
part_009.txt	9423	public class WeaponItemTypeViewDescription : InventoryItemTypeViewDescription // TypeDefIndex: 9694
part_009.txt	9501	public class AmmoItemTypeViewDescription : InventoryItemTypeViewDescription // TypeDefIndex: 9698
part_009.txt	9515	public class HelicopterItemTypeViewDescription : InventoryItemTypeViewDescription // TypeDefIndex: 9721
part_009.txt	13503	public class CameraSettingsUpdater : IUpdater // TypeDefIndex: 9842
part_009.txt	15842	public class SwitchRealmButtonInteractableUpdater : IUpdater // TypeDefIndex: 9923
part_009.txt	18354	private sealed class SteamOpsClient.<>c__DisplayClass5_0 // TypeDefIndex: 10083
part_009.txt	18369	private sealed class SteamOpsClient.<>c__DisplayClass6_0 // TypeDefIndex: 10084
part_009.txt	18384	private struct SteamOpsClient.<Send>d__7<T> : IAsyncStateMachine // TypeDefIndex: 10085
part_009.txt	18419	private struct SteamOpsClient.<StoreInfo>d__4 : IAsyncStateMachine // TypeDefIndex: 10086
part_009.txt	18437	public class SteamOpsClient // TypeDefIndex: 10087
part_009.txt	18479	private struct SteamOpsPaymentsProcessor.<Authorize>d__13 : IAsyncStateMachine // TypeDefIndex: 10088
part_009.txt	18498	private struct SteamOpsPaymentsProcessor.<AuthorizeOrder>d__11 : IAsyncStateMachine // TypeDefIndex: 10089
part_009.txt	18517	private struct SteamOpsPaymentsProcessor.<CreateOrder>d__10 : IAsyncStateMachine // TypeDefIndex: 10090
part_009.txt	18537	private struct SteamOpsPaymentsProcessor.<FinalizeOrder>d__12 : IAsyncStateMachine // TypeDefIndex: 10091
part_009.txt	18556	private struct SteamOpsPaymentsProcessor.<LoadStoreInfo>d__9 : IAsyncStateMachine // TypeDefIndex: 10092
part_009.txt	18574	public class SteamOpsPaymentsProcessor : IPaymentsProcessor // TypeDefIndex: 10093
part_009.txt	18624	public static class SteamOpsRules // TypeDefIndex: 10094
part_009.txt	18632	public static class SteamPresenceKeys // TypeDefIndex: 10095
part_009.txt	18640	public class SteamUpdater : IUpdater // TypeDefIndex: 10096
part_009.txt	18666	public class SteamTransactionsProvider : IUpdater, IDisposable // TypeDefIndex: 10097
part_009.txt	18687	public class SteamFriendsProvider : IUpdater, IDisposable // TypeDefIndex: 10098
part_010.txt	2552	public class ReputationSceneCameraModelUpdater : IUpdater // TypeDefIndex: 10303
part_010.txt	3153	public class ReputationCharacterZoomView : CustomizeSceneCharacterZoomView<ReputationCameraType> // TypeDefIndex: 10337
part_010.txt	3161	public class ReputationSceneView.CameraData // TypeDefIndex: 10339
part_010.txt	4377	private struct SavePlayerPrefsUpdater.<WriteIntoStorage>d__7 : IAsyncStateMachine // TypeDefIndex: 10425
part_010.txt	5456	public class PartyVehiclesModel // TypeDefIndex: 10469
part_010.txt	5594	public class VehicleRotationModel : IRotationModel // TypeDefIndex: 10471
part_010.txt	6246	public class PartyManagerSteamFriendsUpdater : IUpdater // TypeDefIndex: 10496
part_010.txt	9773	public class InventoryRevealModel // TypeDefIndex: 10727
part_010.txt	9795	public class InventoryRevealModels // TypeDefIndex: 10728
part_010.txt	10138	public class VehicleNotificationDialogModelUpdater : IUpdater // TypeDefIndex: 10766
part_010.txt	10543	public class UiCameraCanvasView : MonoBehaviour // TypeDefIndex: 10845
part_010.txt	10891	public class VehicleCharacteristicTooltipData.Vertical : VehicleCharacteristicTooltipData, IEquatable<VehicleCharacteristicTooltipData.Vertical> // TypeDefIndex: 10882
part_010.txt	11046	public class VehicleCharacteristicTooltipData.Horizontal : VehicleCharacteristicTooltipData, IEquatable<VehicleCharacteristicTooltipData.Horizontal> // TypeDefIndex: 10883
part_010.txt	11135	public abstract class VehicleCharacteristicTooltipData : IEquatable<VehicleCharacteristicTooltipData> // TypeDefIndex: 10884
part_010.txt	11776	public class CameraClickInputView : MonoBehaviour, IPointerUpHandler, IEventSystemHandler, IPointerDownHandler, IBeginDragHandler, IEndDragHandler // TypeDefIndex: 10930
part_010.txt	11828	public class CameraDragInputView : MonoBehaviour, IPointerUpHandler, IEventSystemHandler, IPointerDownHandler, IBeginDragHandler, IEndDragHandler, IDragHandler // TypeDefIndex: 10931
part_010.txt	11899	public class CameraHoverInputView : MonoBehaviour, IPointerMoveHandler, IEventSystemHandler, IPointerEnterHandler, IPointerExitHandler // TypeDefIndex: 10932
part_010.txt	11942	public class UiCameraRenderTypeViewUpdater : IUpdater // TypeDefIndex: 10933
part_010.txt	13265	public class CustomizeSceneCameraBrainViewUpdater<TCameraType> : IUpdater // TypeDefIndex: 11011
part_010.txt	13459	public class CustomizeSceneCharacterZoomView.CameraData<T> // TypeDefIndex: 11017
part_010.txt	13943	public class CustomizeSceneRotationView.RotateByCamera<T> // TypeDefIndex: 11025
part_010.txt	16662	public class SkinCenterVehicleRotationResetModelUpdater : IUpdater // TypeDefIndex: 11182
part_010.txt	17018	public class SkinCenterCharacterZoomView : CustomizeSceneCharacterZoomView<SkinCenterCameraType> // TypeDefIndex: 11207
part_010.txt	17082	public class SkinCenterSceneCameraModelUpdater : IUpdater // TypeDefIndex: 11221
part_010.txt	17116	public class SkinCenterSceneView.CameraData // TypeDefIndex: 11231
part_010.txt	17153	public class SkinCenterVehicleCameraStateViewUpdater : IUpdater // TypeDefIndex: 11233
part_010.txt	17191	public class SkinCenterWeaponZoomCameraViewUpdater : IUpdater // TypeDefIndex: 11235
part_010.txt	17228	public class SkinCenterWeaponZoomCamerasView : MonoBehaviour // TypeDefIndex: 11236
part_011.txt	5810	public class ClanBattleCompetitorsTeamsSizeViewDescriptions : ViewDescriptions<ClanBattleCompetitorsTeamsSizeDescription, ClanBattleCompetitorsTeamsSizeViewDescription> // TypeDefIndex: 11434
part_011.txt	5818	public class ClanBattleCompetitorsTeamsSizeViewDescription : IIdentified // TypeDefIndex: 11435
part_011.txt	10746	public class BattlePassRandomItemViewDescriptions : ViewDescriptions<BattlePassRandomItemDescription, BattlePassRandomItemViewDescription> // TypeDefIndex: 11841
part_011.txt	12916	public class SteamAppsFlyer : MonoBehaviour // TypeDefIndex: 11883
part_011.txt	17598	public class CameraScreenRaycaster.CameraRayEnumerator : IEnumerator<ValueTuple<Ray, Camera, bool>>, IEnumerator, IDisposable, IEnumerable<ValueTuple<Ray, Camera, bool>>, IEnumerable // TypeDefIndex: 14468
part_011.txt	17644	private sealed class CameraScreenRaycaster.<>c // TypeDefIndex: 14469
part_011.txt	17662	internal class CameraScreenRaycaster : IScreenRaycaster // TypeDefIndex: 14470
part_011.txt	17687	internal class MainCameraScreenRaycaster : CameraScreenRaycaster // TypeDefIndex: 14471
part_012.txt	1342	public class CameraPixelRectHolder : IDisposable // TypeDefIndex: 16001
part_012.txt	2954	private sealed class UModelerXEditableInternalUtility.<GetChilds>d__0 : IEnumerable<Transform>, IEnumerable, IEnumerator<Transform>, IEnumerator, IDisposable // TypeDefIndex: 16475
part_012.txt	3501	public struct Camera.GateFitParameters // TypeDefIndex: 17092
part_012.txt	3528	public sealed class Camera.CameraCallback : MulticastDelegate // TypeDefIndex: 17096
part_012.txt	3539	public sealed class Camera : Behaviour // TypeDefIndex: 17097
part_012.txt	5467	public struct Initialization.UpdateCameraMotionVectors // TypeDefIndex: 17571
part_012.txt	5491	public struct EarlyUpdate.PhysicsResetInterpolatedTransformPosition // TypeDefIndex: 17608
part_012.txt	5726	internal static class CameraEventUtils // TypeDefIndex: 17798
part_012.txt	5734	internal struct CoreCameraValues : IEquatable<CoreCameraValues> // TypeDefIndex: 17924
part_012.txt	5753	public struct CameraProperties.<layerCullDistances>e__FixedBuffer // TypeDefIndex: 17925
part_012.txt	5759	public struct CameraProperties.<m_CameraCullPlanes>e__FixedBuffer // TypeDefIndex: 17926
part_012.txt	5765	public struct CameraProperties.<m_ShadowCullPlanes>e__FixedBuffer // TypeDefIndex: 17927
part_012.txt	5771	public struct CameraProperties : IEquatable<CameraProperties> // TypeDefIndex: 17928
part_012.txt	5959	public struct CameraPlayable : IPlayable, IEquatable<CameraPlayable> // TypeDefIndex: 18006
part_012.txt	6016	public sealed class ICameraHistoryReadAccess.HistoryRequestDelegate : MulticastDelegate // TypeDefIndex: 18072
part_012.txt	6033	public abstract class CameraHistoryItem : ContextItem // TypeDefIndex: 18074
part_012.txt	6072	public class CameraSwitcher : MonoBehaviour // TypeDefIndex: 18075
part_012.txt	6123	public class FreeCamera : MonoBehaviour // TypeDefIndex: 18076
part_012.txt	6463	public class DebugUI.CameraSelector : DebugUI.ObjectPopupField // TypeDefIndex: 18218
part_012.txt	6909	private class CameraCaptureBridge.CameraEntry // TypeDefIndex: 18488
part_012.txt	6921	public static class CameraCaptureBridge // TypeDefIndex: 18489
part_012.txt	9686	public sealed class PlayerDataStorageFileTransferRequest : Handle // TypeDefIndex: 19719
part_012.txt	9709	public sealed class PlayerDataStorageInterface : Handle // TypeDefIndex: 19720
part_012.txt	10977	public struct WindowsSteamIntegratedPlatformOptionsContainerAddOptions // TypeDefIndex: 20229
part_012.txt	10998	internal struct WindowsSteamIntegratedPlatformOptionsContainerAddOptionsInternal : ISettable<WindowsSteamIntegratedPlatformOptionsContainerAddOptions>, IDisposable // TypeDefIndex: 20230
part_012.txt	11013	public struct WindowsSteamOptions // TypeDefIndex: 20231
part_012.txt	11058	internal struct WindowsSteamOptionsInternal : ISettable<WindowsSteamOptions>, IDisposable // TypeDefIndex: 20232
part_012.txt	11075	public struct WindowsSteamOptionsInitOptions // TypeDefIndex: 20233
part_012.txt	11144	internal struct WindowsSteamOptionsInitOptionsInternal : ISettable<WindowsSteamOptionsInitOptions>, IDisposable // TypeDefIndex: 20234
part_012.txt	19632	private class ScriptableRenderer.VFXProcessCameraPassData // TypeDefIndex: 24104
part_012.txt	19646	public class UniversalCameraData : ContextItem // TypeDefIndex: 24128
part_012.txt	19837	public struct CameraData // TypeDefIndex: 24135
part_012.txt	20139	private struct UniversalRenderer.ClearCameraParams // TypeDefIndex: 24144
part_013.txt	372	private class PostProcessPassRenderGraph.UpdateCameraResolutionPassData // TypeDefIndex: 24258
part_013.txt	523	public class RenderObjects.CustomCameraSettings // TypeDefIndex: 24337
part_013.txt	537	public static class CameraExtensions // TypeDefIndex: 24403
part_013.txt	574	internal static class CameraTypeUtility // TypeDefIndex: 24404
part_013.txt	589	private sealed class UniversalAdditionalCameraData.<>c // TypeDefIndex: 24406
part_013.txt	607	public class UniversalAdditionalCameraData : MonoBehaviour, ISerializationCallbackReceiver, IAdditionalData // TypeDefIndex: 24407
part_013.txt	902	private static class UniversalCameraHistory.TypeId<T> // TypeDefIndex: 24413
part_013.txt	921	private struct UniversalCameraHistory.Item // TypeDefIndex: 24414
part_013.txt	934	public class UniversalCameraHistory : ICameraHistoryReadAccess, ICameraHistoryWriteAccess, IPerFrameHistoryAccessTracker, IDisposable // TypeDefIndex: 24415
part_013.txt	1017	public class UniversalRenderPipeline.CameraMetadataCache.CameraMetadataCacheEntry // TypeDefIndex: 24416
part_013.txt	1028	internal static class UniversalRenderPipeline.CameraMetadataCache // TypeDefIndex: 24417
part_013.txt	1043	private struct UniversalRenderPipeline.CameraRenderingScope : IDisposable // TypeDefIndex: 24422
part_013.txt	1083	public class UniversalRenderPipeline.SingleCameraRequest // TypeDefIndex: 24424
part_013.txt	7619	public sealed class CallbackDispatcher.SteamworksExceptionHandler : MulticastDelegate // TypeDefIndex: 28699
part_013.txt	7659	public sealed class ISteamMatchmakingServerListResponse.ServerResponded : MulticastDelegate // TypeDefIndex: 28709
part_013.txt	7676	public sealed class ISteamMatchmakingServerListResponse.ServerFailedToRespond : MulticastDelegate // TypeDefIndex: 28710
part_013.txt	7693	public sealed class ISteamMatchmakingServerListResponse.RefreshComplete : MulticastDelegate // TypeDefIndex: 28711
part_013.txt	7710	private sealed class ISteamMatchmakingServerListResponse.InternalServerResponded : MulticastDelegate // TypeDefIndex: 28712
part_013.txt	7727	private sealed class ISteamMatchmakingServerListResponse.InternalServerFailedToRespond : MulticastDelegate // TypeDefIndex: 28713
part_013.txt	7744	private sealed class ISteamMatchmakingServerListResponse.InternalRefreshComplete : MulticastDelegate // TypeDefIndex: 28714
part_013.txt	7761	private class ISteamMatchmakingServerListResponse.VTable // TypeDefIndex: 28715
part_013.txt	7774	public class ISteamMatchmakingServerListResponse // TypeDefIndex: 28716
part_013.txt	7813	public sealed class ISteamMatchmakingPingResponse.ServerResponded : MulticastDelegate // TypeDefIndex: 28717
part_013.txt	7830	public sealed class ISteamMatchmakingPingResponse.ServerFailedToRespond : MulticastDelegate // TypeDefIndex: 28718
part_013.txt	7847	private sealed class ISteamMatchmakingPingResponse.InternalServerResponded : MulticastDelegate // TypeDefIndex: 28719
part_013.txt	7864	private sealed class ISteamMatchmakingPingResponse.InternalServerFailedToRespond : MulticastDelegate // TypeDefIndex: 28720
part_013.txt	7881	private class ISteamMatchmakingPingResponse.VTable // TypeDefIndex: 28721
part_013.txt	7893	public class ISteamMatchmakingPingResponse // TypeDefIndex: 28722
part_013.txt	7927	public sealed class ISteamMatchmakingPlayersResponse.AddPlayerToList : MulticastDelegate // TypeDefIndex: 28723
part_013.txt	7944	public sealed class ISteamMatchmakingPlayersResponse.PlayersFailedToRespond : MulticastDelegate // TypeDefIndex: 28724
part_013.txt	7961	public sealed class ISteamMatchmakingPlayersResponse.PlayersRefreshComplete : MulticastDelegate // TypeDefIndex: 28725
part_013.txt	7978	public sealed class ISteamMatchmakingPlayersResponse.InternalAddPlayerToList : MulticastDelegate // TypeDefIndex: 28726
part_013.txt	7995	public sealed class ISteamMatchmakingPlayersResponse.InternalPlayersFailedToRespond : MulticastDelegate // TypeDefIndex: 28727
part_013.txt	8012	public sealed class ISteamMatchmakingPlayersResponse.InternalPlayersRefreshComplete : MulticastDelegate // TypeDefIndex: 28728
part_013.txt	8029	private class ISteamMatchmakingPlayersResponse.VTable // TypeDefIndex: 28729
part_013.txt	8042	public class ISteamMatchmakingPlayersResponse // TypeDefIndex: 28730
part_013.txt	8081	public sealed class ISteamMatchmakingRulesResponse.RulesResponded : MulticastDelegate // TypeDefIndex: 28731
part_013.txt	8098	public sealed class ISteamMatchmakingRulesResponse.RulesFailedToRespond : MulticastDelegate // TypeDefIndex: 28732
part_013.txt	8115	public sealed class ISteamMatchmakingRulesResponse.RulesRefreshComplete : MulticastDelegate // TypeDefIndex: 28733
part_013.txt	8132	public sealed class ISteamMatchmakingRulesResponse.InternalRulesResponded : MulticastDelegate // TypeDefIndex: 28734
part_013.txt	8149	public sealed class ISteamMatchmakingRulesResponse.InternalRulesFailedToRespond : MulticastDelegate // TypeDefIndex: 28735
part_013.txt	8166	public sealed class ISteamMatchmakingRulesResponse.InternalRulesRefreshComplete : MulticastDelegate // TypeDefIndex: 28736
part_013.txt	8183	private class ISteamMatchmakingRulesResponse.VTable // TypeDefIndex: 28737
part_013.txt	8196	public class ISteamMatchmakingRulesResponse // TypeDefIndex: 28738
part_013.txt	8235	public class InteropHelp.SteamParamStringArray // TypeDefIndex: 28740
part_013.txt	8254	public static class SteamAPI // TypeDefIndex: 28746
part_013.txt	8286	public static class SteamEncryptedAppTicket // TypeDefIndex: 28748
part_013.txt	8318	internal static class CSteamAPIContext // TypeDefIndex: 28749
part_013.txt	8435	internal static class CSteamGameServerAPIContext // TypeDefIndex: 28750
part_013.txt	8515	public struct SteamInputDeviceConnected_t // TypeDefIndex: 28820
part_013.txt	8522	public struct SteamInputDeviceDisconnected_t // TypeDefIndex: 28821
part_013.txt	8529	public struct SteamInputConfigurationLoaded_t // TypeDefIndex: 28822
part_013.txt	8542	public struct SteamInputGamepadSlotChange_t // TypeDefIndex: 28823
part_013.txt	8553	public struct SteamInventoryResultReady_t // TypeDefIndex: 28824
part_013.txt	8561	public struct SteamInventoryFullUpdate_t // TypeDefIndex: 28825
part_013.txt	8568	public struct SteamInventoryDefinitionUpdate_t // TypeDefIndex: 28826
part_013.txt	8574	public struct SteamInventoryEligiblePromoItemDefIDs_t // TypeDefIndex: 28827
part_013.txt	8584	public struct SteamInventoryStartPurchaseResult_t // TypeDefIndex: 28828
part_013.txt	8593	public struct SteamInventoryRequestPricesResult_t // TypeDefIndex: 28829
part_013.txt	8612	public struct SteamNetworkingMessagesSessionRequest_t // TypeDefIndex: 28852
part_013.txt	8619	public struct SteamNetworkingMessagesSessionFailed_t // TypeDefIndex: 28853
part_013.txt	8626	public struct SteamNetConnectionStatusChangedCallback_t // TypeDefIndex: 28854
part_013.txt	8635	public struct SteamNetAuthenticationStatus_t // TypeDefIndex: 28855
part_013.txt	8654	public struct SteamRelayNetworkStatus_t // TypeDefIndex: 28856
part_013.txt	8676	public struct SteamParentalSettingsChanged_t // TypeDefIndex: 28857
part_013.txt	8682	public struct SteamRemotePlaySessionConnected_t // TypeDefIndex: 28858
part_013.txt	8689	public struct SteamRemotePlaySessionDisconnected_t // TypeDefIndex: 28859
part_013.txt	8696	public struct SteamRemotePlayTogetherGuestInvite_t // TypeDefIndex: 28860
part_013.txt	8714	public struct SteamTimelineGamePhaseRecordingExists_t // TypeDefIndex: 28888
part_013.txt	8736	public struct SteamTimelineEventRecordingExists_t // TypeDefIndex: 28889
part_013.txt	8744	public struct SteamUGCQueryCompleted_t // TypeDefIndex: 28890
part_013.txt	8767	public struct SteamUGCRequestUGCDetailsResult_t // TypeDefIndex: 28891
part_013.txt	8775	public struct SteamServersConnected_t // TypeDefIndex: 28909
part_013.txt	8781	public struct SteamServerConnectFailure_t // TypeDefIndex: 28910
part_013.txt	8789	public struct SteamServersDisconnected_t // TypeDefIndex: 28911
part_013.txt	8804	public struct SteamAPICallCompleted_t // TypeDefIndex: 28938
part_013.txt	8813	public struct SteamShutdown_t // TypeDefIndex: 28939
part_013.txt	8819	public struct SteamNetworkingFakeIPResult_t // TypeDefIndex: 28949
part_013.txt	8829	public struct SteamItemDetails_t // TypeDefIndex: 29067
part_013.txt	8838	public struct SteamPartyBeaconLocation_t // TypeDefIndex: 29068
part_013.txt	8845	public struct SteamParamStringArray_t // TypeDefIndex: 29073
part_013.txt	8852	public struct SteamUGCDetails_t // TypeDefIndex: 29074
part_013.txt	8923	public struct SteamNetConnectionInfo_t // TypeDefIndex: 29078
part_013.txt	8959	public struct SteamNetConnectionRealTimeStatus_t // TypeDefIndex: 29079
part_013.txt	8978	public struct SteamNetConnectionRealTimeLaneStatus_t // TypeDefIndex: 29080
part_013.txt	8989	public struct SteamNetworkPingLocation_t // TypeDefIndex: 29081
part_013.txt	8995	public static class SteamApps // TypeDefIndex: 29082
part_013.txt	9099	public static class SteamClient // TypeDefIndex: 29083
part_013.txt	9203	public static class SteamFriends // TypeDefIndex: 29084
part_013.txt	9442	public static class SteamGameServer // TypeDefIndex: 29085
part_013.txt	9570	public static class SteamGameServerClient // TypeDefIndex: 29086
part_013.txt	9674	public static class SteamGameServerHTTP // TypeDefIndex: 29087
part_013.txt	9754	public static class SteamGameServerInventory // TypeDefIndex: 29088
part_013.txt	9873	public static class SteamGameServerNetworking // TypeDefIndex: 29089
part_013.txt	9944	public static class SteamGameServerNetworkingMessages // TypeDefIndex: 29090
part_013.txt	9967	public static class SteamGameServerNetworkingSockets // TypeDefIndex: 29091
part_013.txt	10113	public static class SteamGameServerNetworkingUtils // TypeDefIndex: 29092
part_013.txt	10199	public static class SteamGameServerStats // TypeDefIndex: 29093
part_013.txt	10234	public static class SteamGameServerUGC // TypeDefIndex: 29094
part_013.txt	10527	public static class SteamGameServerUtils // TypeDefIndex: 29095
part_013.txt	10643	public static class SteamHTMLSurface // TypeDefIndex: 29096
part_013.txt	10759	public static class SteamHTTP // TypeDefIndex: 29097
part_013.txt	10839	public static class SteamInput // TypeDefIndex: 29098
part_013.txt	10988	public static class SteamInventory // TypeDefIndex: 29099
part_013.txt	11107	public static class SteamMatchmaking // TypeDefIndex: 29100
part_013.txt	11226	public static class SteamMatchmakingServers // TypeDefIndex: 29101
part_013.txt	11282	public static class SteamParties // TypeDefIndex: 29102
part_013.txt	11323	public static class SteamMusic // TypeDefIndex: 29103
part_013.txt	11355	public static class SteamNetworking // TypeDefIndex: 29104
part_013.txt	11426	public static class SteamNetworkingMessages // TypeDefIndex: 29105
part_013.txt	11449	public static class SteamNetworkingSockets // TypeDefIndex: 29106
part_013.txt	11595	public static class SteamNetworkingUtils // TypeDefIndex: 29107
part_013.txt	11681	public static class SteamParentalSettings // TypeDefIndex: 29108
part_013.txt	11704	public static class SteamRemotePlay // TypeDefIndex: 29109
part_013.txt	11754	public static class SteamRemoteStorage // TypeDefIndex: 29110
part_013.txt	11936	public static class SteamScreenshots // TypeDefIndex: 29111
part_013.txt	11968	public static class SteamTimeline // TypeDefIndex: 29112
part_013.txt	12027	public static class SteamUGC // TypeDefIndex: 29113
part_013.txt	12320	public static class SteamUser // TypeDefIndex: 29114
part_013.txt	12424	public static class SteamUserStats // TypeDefIndex: 29115
part_013.txt	12561	public static class SteamUtils // TypeDefIndex: 29116
part_013.txt	12677	public static class SteamVideo // TypeDefIndex: 29117
part_013.txt	12694	public sealed class SteamAPIWarningMessageHook_t : MulticastDelegate // TypeDefIndex: 29120
part_013.txt	12711	public sealed class SteamAPI_CheckCallbackRegistered_t : MulticastDelegate // TypeDefIndex: 29121
part_013.txt	12728	public struct CSteamID : IEquatable<CSteamID>, IComparable<CSteamID> // TypeDefIndex: 29124
part_013.txt	12858	public struct SteamDatagramHostedAddress // TypeDefIndex: 29126
part_013.txt	12870	public struct SteamDatagramRelayAuthTicket.ExtraField.FixedBytes128 // TypeDefIndex: 29128
part_013.txt	12873	private struct SteamDatagramRelayAuthTicket.ExtraField.OptionValue // TypeDefIndex: 29129
part_013.txt	12881	private struct SteamDatagramRelayAuthTicket.ExtraField // TypeDefIndex: 29130
part_013.txt	12889	public struct SteamDatagramRelayAuthTicket // TypeDefIndex: 29131
part_013.txt	12909	public sealed class SteamInputActionEventCallbackPointer : MulticastDelegate // TypeDefIndex: 29140
part_013.txt	12926	public struct SteamInputActionEvent_t.AnalogAction_t // TypeDefIndex: 29141
part_013.txt	12933	public struct SteamInputActionEvent_t.DigitalAction_t // TypeDefIndex: 29142
part_013.txt	12940	public struct SteamInputActionEvent_t.OptionValue // TypeDefIndex: 29143
part_013.txt	12947	public struct SteamInputActionEvent_t // TypeDefIndex: 29144
part_013.txt	12955	public struct SteamInventoryResult_t : IEquatable<SteamInventoryResult_t>, IComparable<SteamInventoryResult_t> // TypeDefIndex: 29145
part_013.txt	12997	public struct SteamInventoryUpdateHandle_t : IEquatable<SteamInventoryUpdateHandle_t>, IComparable<SteamInventoryUpdateHandle_t> // TypeDefIndex: 29146
part_013.txt	13039	public struct SteamItemDef_t : IEquatable<SteamItemDef_t>, IComparable<SteamItemDef_t> // TypeDefIndex: 29147
part_013.txt	13077	public struct SteamItemInstanceID_t : IEquatable<SteamItemInstanceID_t>, IComparable<SteamItemInstanceID_t> // TypeDefIndex: 29148
part_013.txt	13119	public struct ISteamNetworkingConnectionSignaling // TypeDefIndex: 29153
part_013.txt	13130	public struct ISteamNetworkingSignalingRecvContext // TypeDefIndex: 29154
part_013.txt	13141	public sealed class FSteamNetworkingSocketsDebugOutput : MulticastDelegate // TypeDefIndex: 29155
part_013.txt	13158	public struct HSteamListenSocket : IEquatable<HSteamListenSocket>, IComparable<HSteamListenSocket> // TypeDefIndex: 29156
part_013.txt	13200	public struct HSteamNetConnection : IEquatable<HSteamNetConnection>, IComparable<HSteamNetConnection> // TypeDefIndex: 29157
part_013.txt	13242	public struct HSteamNetPollGroup : IEquatable<HSteamNetPollGroup>, IComparable<HSteamNetPollGroup> // TypeDefIndex: 29158
part_013.txt	13284	public struct SteamNetworkingConfigValue_t.OptionValue // TypeDefIndex: 29159
part_013.txt	13294	public struct SteamNetworkingConfigValue_t // TypeDefIndex: 29160
part_013.txt	13302	public struct SteamNetworkingErrMsg // TypeDefIndex: 29161
part_013.txt	13308	public struct SteamNetworkingIPAddr : IEquatable<SteamNetworkingIPAddr> // TypeDefIndex: 29162
part_013.txt	13357	public struct SteamNetworkingIdentity : IEquatable<SteamNetworkingIdentity> // TypeDefIndex: 29163
part_013.txt	13477	public struct SteamNetworkingMessage_t // TypeDefIndex: 29164
part_013.txt	13507	public struct SteamNetworkingMicroseconds : IEquatable<SteamNetworkingMicroseconds>, IComparable<SteamNetworkingMicroseconds> // TypeDefIndex: 29165
part_013.txt	13545	public struct SteamNetworkingPOPID : IEquatable<SteamNetworkingPOPID>, IComparable<SteamNetworkingPOPID> // TypeDefIndex: 29166
part_013.txt	13583	public struct SteamAPICall_t : IEquatable<SteamAPICall_t>, IComparable<SteamAPICall_t> // TypeDefIndex: 29182
part_013.txt	13625	public struct SteamIPAddress_t // TypeDefIndex: 29183
part_013.txt	13650	public struct SteamLeaderboardEntries_t : IEquatable<SteamLeaderboardEntries_t>, IComparable<SteamLeaderboardEntries_t> // TypeDefIndex: 29186
part_013.txt	13688	public struct SteamLeaderboard_t : IEquatable<SteamLeaderboard_t>, IComparable<SteamLeaderboard_t> // TypeDefIndex: 29187
part_013.txt	13726	public struct HSteamPipe : IEquatable<HSteamPipe>, IComparable<HSteamPipe> // TypeDefIndex: 29188
part_013.txt	13764	public struct HSteamUser : IEquatable<HSteamUser>, IComparable<HSteamUser> // TypeDefIndex: 29189
part_013.txt	15551	public class CinemachineCameraOffset : CinemachineExtension // TypeDefIndex: 29601
part_013.txt	15624	public struct CinemachineBlendListCamera.Instruction // TypeDefIndex: 29612
part_013.txt	15636	public class CinemachineBlendListCamera : CinemachineVirtualCameraBase // TypeDefIndex: 29613
part_013.txt	15754	public class CinemachineExternalCamera : CinemachineVirtualCameraBase // TypeDefIndex: 29636
part_013.txt	15800	public class CinemachineMixingCamera : CinemachineVirtualCameraBase // TypeDefIndex: 29645
part_013.txt	15915	public struct CinemachineStateDrivenCamera.Instruction // TypeDefIndex: 29652
part_013.txt	15928	internal struct CinemachineStateDrivenCamera.ParentHash // TypeDefIndex: 29653
part_013.txt	15940	private struct CinemachineStateDrivenCamera.HashPair // TypeDefIndex: 29654
part_013.txt	15947	public class CinemachineStateDrivenCamera : CinemachineVirtualCameraBase // TypeDefIndex: 29655
part_013.txt	16097	public sealed class CinemachineVirtualCamera.CreatePipelineDelegate : MulticastDelegate // TypeDefIndex: 29666
part_013.txt	16114	public sealed class CinemachineVirtualCamera.DestroyPipelineDelegate : MulticastDelegate // TypeDefIndex: 29667
part_013.txt	16131	private sealed class CinemachineVirtualCamera.<>c // TypeDefIndex: 29668
part_013.txt	16153	public class CinemachineVirtualCamera : CinemachineVirtualCameraBase // TypeDefIndex: 29669
part_013.txt	16300	public struct CameraState.CustomBlendable // TypeDefIndex: 29701
part_013.txt	16312	public struct CameraState // TypeDefIndex: 29702
part_013.txt	16400	internal class StaticPointVirtualCamera : ICinemachineCamera // TypeDefIndex: 29706
part_013.txt	16501	internal class BlendSourceVirtualCamera : ICinemachineCamera // TypeDefIndex: 29707
part_013.txt	16606	public struct CinemachineVirtualCameraBase.TransitionParams // TypeDefIndex: 29739
part_013.txt	16618	private sealed class CinemachineVirtualCameraBase.<>c // TypeDefIndex: 29740
part_013.txt	16636	public abstract class CinemachineVirtualCameraBase : MonoBehaviour, ICinemachineCamera, ISerializationCallbackReceiver // TypeDefIndex: 29741
part_013.txt	17207	internal class GaussianWindow1D_CameraRotation : GaussianWindow1d<Vector2> // TypeDefIndex: 29836
part_014.txt	127	public class LocationBuilderPlotsDamageZonesModel : ILocationBuilderPlotsDamageZonesModel // TypeDefIndex: 30464
part_014.txt	155	public class LocationBuilderPlotSlotDamageZonesModel : ILocationBuilderPlotSlotDamageZonesModel // TypeDefIndex: 30468
part_014.txt	238	public class UpdateVehiclesRuntimeModelsUpdater : IClientUpdater // TypeDefIndex: 30481
part_014.txt	715	public class BattleCharacterStaminaClientSystem : BattleCharacterStaminaSystem // TypeDefIndex: 30504
part_014.txt	740	public class HelicopterAnyPredictionSavePhysicsAndTickDataSystem : System<ValueTuple<PhysicsBodyId, TimelineSnapshotsData<HelicopterTimelineData>, TimelineExtrapolationsData<HelicopterTimelineData>, PhysicsEntitySubStepSnapshotsModel, HelicopterThrustInputModel, VehicleEngineTickDataModel, VehicleWaterTickDataModel, ValueTuple<VehicleWheelSuspensionTickDataModel[]>>> // TypeDefIndex: 30513
part_014.txt	754	public class HelicopterAnyPredictionUpdatePhysicsAndTickDataSystem : System<ValueTuple<PhysicsBodyId, TimelineSnapshotsData<HelicopterTimelineData>, TimelineExtrapolationsData<HelicopterTimelineData>, VehicleEngineTickDataModel, VehicleWaterTickDataModel, VehicleWheelSuspensionTickDataModel[]>> // TypeDefIndex: 30514
part_014.txt	1238	public class VehicleCollisionsWithBreakableCollidersModel : IVehicleCollisionsWithBreakableCollidersModel // TypeDefIndex: 30583
part_014.txt	1258	public class VehiclesCollisionsModel : IVehiclesCollisionsModel // TypeDefIndex: 30584
part_014.txt	1304	public class PredictionWorldEntitiesModel : IPredictionWorldEntitiesModel // TypeDefIndex: 30586
part_014.txt	1827	public class BattleEntityDataModels : IBattleEntityDataModels // TypeDefIndex: 30602
part_014.txt	2309	public class SettlementConstructionDamageZonesUpdater<TModel, TValue> : IClientUpdater // TypeDefIndex: 30649
part_014.txt	4416	public class RealmNearestCameraSectorModelUpdater : IUpdater // TypeDefIndex: 30722
part_014.txt	9033	public class KeyboardMapCameraModelZoomUpdater : IUpdater // TypeDefIndex: 30859
part_014.txt	9050	public class MapCameraLastScreenPositionModel // TypeDefIndex: 30860
part_014.txt	9073	public class MapCameraModel // TypeDefIndex: 30861
part_014.txt	9225	public class MapCameraModelDragUpdater : IUpdater // TypeDefIndex: 30862
part_014.txt	9244	public class MapCameraSettingsViewDescription : ScriptableObject, ISerializationCallbackReceiver // TypeDefIndex: 30863
part_014.txt	9503	public static class MapCameraUtils // TypeDefIndex: 30864
part_014.txt	9517	public class MapCameraView : MonoBehaviour // TypeDefIndex: 30865
part_014.txt	9532	public class MapCameraViewUpdater : IUpdater // TypeDefIndex: 30866
part_014.txt	9583	public class TouchMapCameraModelZoomUpdater : IUpdater // TypeDefIndex: 30870
part_014.txt	10479	internal struct CPUPerCameraInstanceData.PerCameraInstanceDataArrays : IDisposable // TypeDefIndex: 31798
part_014.txt	10509	internal struct CPUPerCameraInstanceData : IDisposable // TypeDefIndex: 31799
part_014.txt	10645	public class PixelPerfectCamera : MonoBehaviour, IPixelPerfectCamera, ISerializationCallbackReceiver // TypeDefIndex: 31989
part_014.txt	10804	internal class PixelPerfectCameraInternal : ISerializationCallbackReceiver // TypeDefIndex: 31991
part_014.txt	10845	private class CopyCameraSortingLayerPass.PassData // TypeDefIndex: 31996
part_014.txt	10856	private sealed class CopyCameraSortingLayerPass.<>c // TypeDefIndex: 31997
part_014.txt	10874	internal class CopyCameraSortingLayerPass : ScriptableRenderPass // TypeDefIndex: 31998
part_014.txt	10946	public class SteamReceipt : IEquatable<SteamReceipt> // TypeDefIndex: 32157
part_014.txt	12012	public abstract class BaseHealthBarView : MonoBehaviour // TypeDefIndex: 32798
part_014.txt	12117	public class HealthBarView : BaseHealthBarView // TypeDefIndex: 32827
part_014.txt	12182	public class SegmentedHealthBarView : BaseHealthBarView // TypeDefIndex: 32899
part_014.txt	18106	internal struct CameraFovBuffer // TypeDefIndex: 35259
part_014.txt	18137	public class CameraFovAnimationProperty : TransformAnimationPropertyNode<CameraFovPropertyKey> // TypeDefIndex: 35264
part_014.txt	18151	public class CameraFovPropertyKey : AnimationPropertyKey // TypeDefIndex: 35265
part_014.txt	18163	public class CameraPositionAnimationProperty : TransformAnimationPropertyNode<PositionKey> // TypeDefIndex: 35266
part_014.txt	18177	public class PositionAnimationProperty : TransformAnimationPropertyNode<PositionKey> // TypeDefIndex: 35270
part_014.txt	18269	private class HBAORendererFeature.HBAORenderPass.CameraHistoryBuffers // TypeDefIndex: 35372
part_015.txt	564	public class StartGameError.SteamInitializationError : StartGameError.Error, IEquatable<StartGameError.SteamInitializationError> // TypeDefIndex: 36021
part_015.txt	635	public class StartGameError.SteamAuthTicketInvalidError : StartGameError, IEquatable<StartGameError.SteamAuthTicketInvalidError> // TypeDefIndex: 36022
part_015.txt	717	public class StartGameError.SteamAuthTicketFailedError : StartGameError, IEquatable<StartGameError.SteamAuthTicketFailedError> // TypeDefIndex: 36023
part_015.txt	804	public class StartGameError.SteamAuthTicketTimeoutError : StartGameError, IEquatable<StartGameError.SteamAuthTicketTimeoutError> // TypeDefIndex: 36024
part_015.txt	1684	public class WorldAOCamera : MonoBehaviour // TypeDefIndex: 36700
part_015.txt	1913	public class CameraPlanes // TypeDefIndex: 36757
part_015.txt	2017	internal class CameraRaycastHelper // TypeDefIndex: 36812
part_015.txt	2416	public struct CameraBlendData // TypeDefIndex: 36916
part_015.txt	2430	internal static class CameraCollisionsExtension // TypeDefIndex: 36918
part_015.txt	2447	public class MixingCamera : CinemachineVirtualCameraBase, ISerializationCallbackReceiver // TypeDefIndex: 36919
part_015.txt	2521	public class ZoomCamera : MixingCamera // TypeDefIndex: 36920
part_015.txt	2557	public class CinemachineAimingCameraFollow : Cinemachine3rdPersonFollow // TypeDefIndex: 36921
part_015.txt	2618	public class MixingCameraBlendModel // TypeDefIndex: 36924
part_015.txt	2654	public class MixingCameraBlendUpdater : IUpdater // TypeDefIndex: 36925
part_015.txt	2689	public class SphereCastCameraExtension.SphereCastResult // TypeDefIndex: 36926
part_015.txt	2705	internal static class SphereCastCameraExtension // TypeDefIndex: 36927
part_015.txt	2939	public struct VFXCameraXRSettings // TypeDefIndex: 37057
part_015.txt	3349	public class PositionTweenAnimation : TransformTweenAnimation // TypeDefIndex: 37262
part_015.txt	3472	private sealed class EosSteamAuthorizer.<>c__DisplayClass3_0 // TypeDefIndex: 37439
part_015.txt	3488	private sealed class EosSteamAuthorizer.<>c__DisplayClass4_0 // TypeDefIndex: 37440
part_015.txt	3504	private struct EosSteamAuthorizer.<Login>d__2 : IAsyncStateMachine // TypeDefIndex: 37441
part_015.txt	3523	public class EosSteamAuthorizer : IEosAuthorizer // TypeDefIndex: 37442
part_015.txt	3965	private struct SteamWebApiTicketProvider.<Provide>d__4 : IAsyncStateMachine // TypeDefIndex: 37823
part_015.txt	3984	public class SteamWebApiTicketProvider : IDisposable // TypeDefIndex: 37824
part_015.txt	4010	private struct SteamTokenProvider.<Provide>d__8 : IAsyncStateMachine // TypeDefIndex: 37825
part_015.txt	4030	public class SteamTokenProvider : ITokenProvider // TypeDefIndex: 37826
part_015.txt	4134	public struct CullShadowsByDistanceToCamera : IJobParallelFor // TypeDefIndex: 37875
part_015.txt	4473	internal static class CameraCaptureBridge // TypeDefIndex: 38130

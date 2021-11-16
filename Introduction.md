BrachydiumGui is a fabric gui library to make the process of creating BlockEntity UI's easier.
Vanilla Minecraft requires you to create a `ScreenHandler` and a `HandledScreen` class which both have to be registered. In Brachydium you don't need to create a single class and you don't need to (but can) register anything.

UI's are not limited to BlockEntities, you can also open them with an Item or a different event. For each different "opening event" there needs to be a `UIFactory`. By default there's only a `BlockEntityUiFactory`. To open the ui you simply call `UIFactory.openUI(UIHolder, PlayerEntity)`.

This is how a implementation for a block could look like.
```java
public class TestBlock extends Block implements BlockEntityProvider {

    public TestBlock() {
        super(FabricBlockSettings.of(Material.METAL));
    }

    @Nullable
    @Override
    public BlockEntity createBlockEntity(BlockPos pos, BlockState state) {
        return new TestBlockEntity(pos, state);
    }

    @Override
    public ActionResult onUse(BlockState state, World world, BlockPos pos, PlayerEntity player, Hand hand, BlockHitResult hit) {
        if(!world.isClient) {
            BlockEntity be = world.getBlockEntity(pos);
            if (be instanceof TestBlockEntity tbe) {
                if (BlockEntityUiFactory.INSTANCE.openUI(tbe, player))
                    return ActionResult.SUCCESS;
            }
        }
        return super.onUse(state, world, pos, player, hand, hit);
    }
}
```
Let's see the TestBlockEntity
```java
public class TestBlockEntity extends BlockEntityWithGui {

    public static BlockEntityType<TestBlockEntity> TYPE;

    public TestBlockEntity(BlockPos pos, BlockState state) {
        super(TYPE, pos, state);
    }

    @Override
    public boolean hasUI() {
        return true;
    }

    @Override
    public @NotNull Gui createUi(PlayerEntity player) {
        return Gui.defaultBuilder(player)
                .bindPlayerInventory(EdgeInset.all(7), Alignment.BottomCenter)
                .widget(new DraggableWidget(
                        new SpriteWidget(TextureArea.fullImage("brachydiumgui", "icon"),32, 32))
                        .setAlignment(Alignment.TopCenter)
                        .setMargin(EdgeInset.top(16)))
                .build();
    }
}
```
Your BlockEntity doesn't need to extend `BlockEntityWithGui`, but it needs to implement `UIHolder` and you need to create a custom `UIFactory` and register it

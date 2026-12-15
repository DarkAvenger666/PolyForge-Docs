# Vulkan рендеринг

В приложении реализован собственный рендерер на базе **Vulkan**.

## Этапы пайплайна

![Пайплайн Vulkan](images/vulkan-pipeline.jpg)

### Основные компоненты

```dart
// Пример инициализации Vulkan в контексте Flutter (псевдокод)
Future<void> initVulkan() async {
  final instance = await createVulkanInstance();
  final device = await createLogicalDevice(instance);
  final swapchain = await createSwapchain(device);
  // Загрузка моделей и рендеринг
}
```

- Создаётся Instance Vulkan
- Выбирается физическое устройство
- Создаётся логическое устройство
- Настраивается Swapchain для отображения

### Преимущества собственного рендера

1. Полный контроль над пайплайном.
2. Оптимизация под мобильные GPU.
3. Поддержка современных расширений Vulkan.

> Цитата: "Vulkan provides a more explicit control over the GPU compared to OpenGL."

[Официальный сайт Khronos Vulkan](https://www.khronos.org/vulkan/)

![Изображение в ссылке](https://www.khronos.org/vulkan/)

# Кратко про Google Benchmarks

## ШАГ 1: установка

```python
git clone https://github.com/google/benchmark.git #в любой папке на устройстве,главное чтобы был гит

cd benchmark

cmake -E make_directory "build"

cmake -DBENCHMARK_DOWNLOAD_DEPENDENCIES=on -DCMAKE_BUILD_TYPE=Release -S . -B "build" 

cmake -G "Visual Studio 17 2022" -DBENCHMARK_ENABLE_TESTING=OFF -DCMAKE_BUILD_TYPE=Release -S . -B "build" #Если студия 2022,как у меня

cmake --build "build" --config Release #Именно Релиз,ибо в Дебаг будут некорректные измерения 
```

## ШАГ 2: структуру бенчмарка

```cpp
#include <benchmark/benchmark.h>

static void test_func(benchmark::State& state){
    int sum = 0;
    for (auto _ : state) { //для количества итераций внутри state
        sum+=1;
        benchmark::DoNotOptimize(sum); // компилятор умный и понимает,
// что sum дальше не используется,поэтому без этой строки не будет делать цикл
  }
}

BENCHMARK(test_func)->спец_функ()->спец_функ()->спец_функ();//вызов бенчмарка для конкретной функции,описанной выше
// Доступны спец функции:
->Arg(1024)                          // Одиночный аргумент
->Args({100, 500})                   // Несколько аргументов за один запуск
->RangeMultiplier(2)                 // Множитель для Range (по умолчанию 8)
->Range(8, 4096)                     // Геометрический диапазон (8, 16, 32 ... 4096)
->DenseRange(2, 10, 2)               // Линейный диапазон с шагом (2, 4, 6, 8, 10)
->ArgNames({"Size", "Threads"})      // Имена аргументов в выводе таблицы
->Unit(benchmark::kMicrosecond)      // Единица времени (kNanosecond, kMicrosecond, kMillisecond, kSecond)
->Complexity(benchmark::oNLogN)      // Ожидаемая сложность (o1, oN, oNLogN, oNSquared, oAuto)
->Iterations(10000)                  // Фиксированное число итераций (отключает автоподбор)
->MinTime(1.5)                       // Минимальное время прогона в секундах
->MinWarmUpTime(0.5)                 // Время прогрева кэша перед замером в секундах
->Repetitions(5)                     // Количество повторов для расчёта статистики
->ReportAggregatesOnly(true)         // Выводить только сводку (mean, median, stddev, cv)
->UseRealTime()                      // Считать основным реальное время (Wall time), а не CPU

// Точка входа (создаёт стандартный main)
BENCHMARK_MAIN();

state.PauseTiming(); //остановка таймера
state.ResumeTiming(); //его возобновление

для своего тест класса необходимо:

public benchmark::Fixture //унаследоваться от специального класса

//переопределить функции для подготовки и завершения прогона:
void SetUp(const ::benchmark::State& state)override 
void TearDown(::benchmark::State& state)override

//для каждого теста вместо static void func
BENCHMARK_DEFINE_F(CaseName, FuncName)(benchmark::State& state)

// для каждого вместо BENCHMARK(FuncName)
BENCHMARK_REGISTER_F(CaseName, FuncName) 
```

## ШАГ 3: Пример из 3-x бенчмарков для моего ART

```cpp
#include <benchmark/benchmark.h>
#include "Artree.h"
#include <random>
#include <string>
#include <vector>
#include <cstdint>

struct TestData {
    std::vector<std::string> keys;
    std::vector<int> values;
};

TestData generate_test_data(int count, int min_str_len, int max_str_len) {
    TestData data;
    data.keys.reserve(count);
    data.values.reserve(count);
    std::random_device rd;
    std::mt19937 gen(rd());

    std::uniform_int_distribution<int> len_dist(min_str_len, max_str_len);
    std::uniform_int_distribution<int> char_dist('a', 'z');
    std::uniform_int_distribution<int> val_dist(1, 1'000'000);

    const std::string charset = "abcdefghijklmnopqrstuvwxyz";

    for (int i = 0; i < count; ++i) {
        int len = len_dist(gen);
        std::string str;
        str.reserve(len);
        for (int j = 0; j < len; ++j) {
            str += static_cast<char>(char_dist(gen));
        }
        data.keys.push_back(std::move(str));
        data.values.push_back(val_dist(gen));
    }
    return data;
}
std::vector<int> rng(int begin, int end, int count) {
    std::vector<int> v;
    for (int i = 0; i < count; i++) {
        v.push_back((std::rand() % end) + begin);
    }
    return v;
}

class ArtTest : public benchmark::Fixture {
public:
    std::unique_ptr<ARTree<int>> tree;
    int bytes;
    int count;
    TestData data;
    TestData empty_data;
    std::vector<int> indices;
    void SetUp(const ::benchmark::State& state)override {
        tree = std::make_unique<ARTree<int>>();
        bytes = 1 << state.range(0);
        count = (bytes / sizeof(int) / 2);
        data = generate_test_data(count, 4, 24);
        empty_data = generate_test_data(count,1,1);
        indices.clear();
        indices.reserve(count);
        for (auto i : rng(0, count, count)) {
            indices.push_back(i);
        }
    }
    void TearDown(::benchmark::State& state)override {
        state.SetBytesProcessed(long(state.iterations()) * long(bytes));
        state.SetLabel(std::to_string(bytes / 1024) + "kb");
    }

};


BENCHMARK_DEFINE_F(ArtTest, testIns)(benchmark::State& state) {
    for (auto _ : state) {
        state.PauseTiming();
        tree = std::make_unique<ARTree<int>>();
        state.ResumeTiming();
        for (int i = 0; i < count; ++i) {
            tree->insert(data.keys[i], data.values[i]);
        }
        benchmark::DoNotOptimize(tree);
    }
}

BENCHMARK_DEFINE_F(ArtTest, testSearch)(benchmark::State& state) {
    for (int i = 0; i < count; ++i) {
        tree->insert(data.keys[i], data.values[i]);
    }
    for (auto _ : state) {
        for (int i = 0; i < count; ++i) {
            tree->search(data.keys[indices[i]]);
        }
        benchmark::DoNotOptimize(tree);
    }
}

BENCHMARK_DEFINE_F(ArtTest, testEmptySearch)(benchmark::State& state) {
    for (int i = 0; i < count; ++i) {
        tree->insert(data.keys[i], data.values[i]);
    }

    for (auto _ : state) {
        for (int i = 0; i < count; ++i) {
            tree->search(empty_data.keys[indices[i]]);
        }
        benchmark::DoNotOptimize(tree);
    }
}

BENCHMARK_REGISTER_F(ArtTest,testIns)->Iterations(1)->DenseRange(2, 23)->Unit(benchmark::kMillisecond)->ReportAggregatesOnly(false);
BENCHMARK_REGISTER_F(ArtTest, testSearch)->Iterations(1)->DenseRange(2, 23)->Unit(benchmark::kMillisecond)->ReportAggregatesOnly(false);
BENCHMARK_REGISTER_F(ArtTest, testEmptySearch)->Iterations(1)->DenseRange(2, 23)->Unit(benchmark::kMillisecond)->ReportAggregatesOnly(false);

BENCHMARK_MAIN();
```
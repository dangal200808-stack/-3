#include <iostream>
#include <vector>
#include <string>
#include <sstream>
#include <iomanip>
#include <random>
#include <cmath>
#include <algorithm>
#include <limits>
#include <omp.h>

#ifdef _WIN32
#include <windows.h>
#endif

// ============================================================================
// ЗАГАЛЬНІ УТИЛІТИ ТА ЗАХИСТ ВІД НЕКОРЕКТНОГО ВВЕДЕННЯ
// ============================================================================
namespace Utils {
    int getValidInt(const std::string& prompt, int minVal, int maxVal) {
        int value;
        while (true) {
            std::cout << prompt;
            if (std::cin >> value && value >= minVal && value <= maxVal) {
                std::cin.ignore((std::numeric_limits<std::streamsize>::max)(), '\n');
                return value;
            }
            std::cout << "[Помилка] Введіть ціле число від " << minVal << " до " << maxVal << ".\n";
            std::cin.clear();
            std::cin.ignore((std::numeric_limits<std::streamsize>::max)(), '\n');
        }
    }

    void printDivider(char ch = '=', int len = 72) {
        std::cout << std::string(len, ch) << "\n";
    }
}

// ============================================================================
// ЗАВДАННЯ 1: ОБЧИСЛЕННЯ СУМИ ПОЛІНОМІВ (ВАРІАНТ 5)
// C[i] = -0.02 * A[i]^3 + 0.3 * A[i]^2 - 1.0 * A[i] + 5.0
// ============================================================================
namespace PolynomialTask {
    inline double formulaVariant5(double a, double b) {
        (void)b; // Поліном 5-го варіанта залежить лише від масиву A
        // Схема Горнера для мінімізації кількості операцій множення
        return ((-0.02 * a + 0.3) * a - 1.0) * a + 5.0;
    }

    double runSequential(const std::vector<double>& A, const std::vector<double>& B, std::vector<double>& C) {
        const size_t n = A.size();
        double t0 = omp_get_wtime();
        for (size_t i = 0; i < n; ++i) {
            C[i] = formulaVariant5(A[i], B[i]);
        }
        return (omp_get_wtime() - t0) * 1000.0;
    }

    double runParallel(const std::vector<double>& A, const std::vector<double>& B, std::vector<double>& C, int threads) {
        const int n = static_cast<int>(A.size());
        omp_set_dynamic(0);
        double t0 = omp_get_wtime();
#pragma omp parallel for num_threads(threads) schedule(static)
        for (int i = 0; i < n; ++i) {
            C[i] = formulaVariant5(A[i], B[i]);
        }
        return (omp_get_wtime() - t0) * 1000.0;
    }

    void executeBenchmark(size_t n, int th1, int th2) {
        std::vector<double> A(n), B(n), C_seq(n), C_par1(n), C_par2(n);

        std::mt19937_64 rng(2026);
        std::uniform_real_distribution<double> dist(-50.0, 50.0);
        for (size_t i = 0; i < n; ++i) {
            A[i] = dist(rng);
            B[i] = dist(rng);
        }

        // Прогрів кешу процесора
        runSequential(A, B, C_seq);

        double timeSeq = runSequential(A, B, C_seq);
        double timePar1 = runParallel(A, B, C_par1, th1);
        double timePar2 = runParallel(A, B, C_par2, th2);

        bool match1 = true, match2 = true;
        for (size_t i = 0; i < n; ++i) {
            if (std::abs(C_seq[i] - C_par1[i]) > 1e-11) match1 = false;
            if (std::abs(C_seq[i] - C_par2[i]) > 1e-11) match2 = false;
        }

        std::cout << "\n";
        Utils::printDivider('=');
        std::cout << " ЗАВДАННЯ 1 | ВАРІАНТ 5 | РОЗМІРНІСТЬ МАСИВІВ N = " << n << "\n";
        Utils::printDivider('=');
        std::cout << std::fixed << std::setprecision(4);
        std::cout << std::left << std::setw(28) << "Режим обчислення"
            << std::setw(16) << "Час (мс)"
            << std::setw(16) << "Прискорення"
            << "Верифікація\n";
        Utils::printDivider('-');

        std::cout << std::left << std::setw(28) << "Послідовний (1 потік)"
            << std::setw(16) << timeSeq
            << std::setw(16) << "1.00x"
            << "Еталон\n";

        std::cout << std::left << std::setw(28) << ("Паралельний (" + std::to_string(th1) + " потоки)")
            << std::setw(16) << timePar1
            << std::setw(15) << (timePar1 > 0 ? timeSeq / timePar1 : 0.0) << "x"
            << (match1 ? "OK" : "ПОМИЛКА") << "\n";

        std::cout << std::left << std::setw(28) << ("Паралельний (" + std::to_string(th2) + " потоків)")
            << std::setw(16) << timePar2
            << std::setw(15) << (timePar2 > 0 ? timeSeq / timePar2 : 0.0) << "x"
            << (match2 ? "OK" : "ПОМИЛКА") << "\n";

        std::cout << "\nПриклад обчислень (перші 3 елементи):\n";
        for (int i = 0; i < 3; ++i) {
            std::cout << "  i=" << i << ": A[" << i << "] = " << std::setw(9) << A[i]
                << "  -->  C[" << i << "] = " << C_seq[i] << "\n";
        }
    }

    void menu(int th1, int th2) {
        while (true) {
            std::cout << "\n--- МЕНЮ ЗАВДАННЯ 1 (Поліном, Варіант 5) ---\n";
            std::cout << "1. Запустити серію тестів для звіту (N = 10 000, 100 000, 1 000 000)\n";
            std::cout << "2. Задати власну розмірність N (від 10 000 до 1 000 000)\n";
            std::cout << "0. Повернутися до головного меню\n";
            int cmd = Utils::getValidInt("Оберіть дію: ", 0, 2);
            if (cmd == 0) break;
            if (cmd == 1) {
                executeBenchmark(10000, th1, th2);
                executeBenchmark(100000, th1, th2);
                executeBenchmark(1000000, th1, th2);
            }
            else {
                int customN = Utils::getValidInt("Введіть N (10000..1000000): ", 10000, 1000000);
                executeBenchmark(static_cast<size_t>(customN), th1, th2);
            }
        }
    }
}

// ============================================================================
// ЗАВДАННЯ 2: ПАРАЛЕЛЬНИЙ АЛГОРИТМ ФЛОЙДА-УОРШЕЛЛА (OPENMP)
// ============================================================================
namespace FloydTask {
    constexpr int INF = 100000000;
    using Matrix = std::vector<std::vector<int>>;

    struct RunStats {
        Matrix dist;
        Matrix next;
        double totalMs = 0.0;
        std::vector<double> perThreadMs;
        bool hasNegativeCycle = false;
    };

    // Матриці з Додатку 2 (Тест 5 — основний за варіантом)
    Matrix getPresetMatrix(int testId) {
        switch (testId) {
        case 1: return {
            { 0, INF, INF, INF, INF, INF, INF },
            { 1,   0,  -1,   5, INF, INF, INF },
            { 2,   4,   0,   3, INF,  -2,   6 },
            { 7,   8,  -4,   0, INF, INF, INF },
            { INF,  10, INF,  11,   0, INF,   9 },
            { 12, INF,  13, INF,  14,   0, INF },
            { -5,  15, INF,  -6, INF,  16,   0 }
        };
        case 2: return {
            { 0, INF,   1, INF,   3, INF,   4 },
            { INF,   0, INF,   5, INF, INF, INF },
            { 2, INF,   0, INF, INF,  -2,   6 },
            { 7,   8, INF,   0, INF, INF, INF },
            { INF,  10, INF,  11,   0, INF,   9 },
            { 12, INF,  13, INF, INF,   0, INF },
            { -3,  14, INF,  -1, INF, INF,   0 }
        };
        case 3: return {
            { 0, INF,   1, INF,  15, INF, INF },
            { INF,   0,  -1,   3, INF,   4, INF },
            { 2, INF,   0,  -2, INF, INF,   6 },
            { 7,   8,   5,   0, INF, INF, INF },
            { INF,  10, INF,  11,   0, INF,   9 },
            { 12, INF,  13, INF,  14,   0, INF },
            { 15, INF, INF,  -6, INF,  -3,   0 }
        };
        case 4: return {
            { 0, INF,   1, INF,   3, INF,   4 },
            { 2,   0, INF,   5, INF, INF, INF },
            { -2, INF,   0, INF, INF,  -2,   6 },
            { INF,   8, INF,   0, INF, INF, INF },
            { INF, INF, INF,   7,   0, INF,   9 },
            { 11, INF,  12, INF, INF,   0, INF },
            { INF,  -4, INF,  -1, INF,  10,   0 }
        };
        case 5: // Тест 5 (Додаток 2)
        default: return {
            { 0,   1,   2,   7, INF,  12, INF },
            { INF,   0,  -1,   5, INF, INF, INF },
            { INF, INF,   0,   3, INF,   6, INF },
            { INF,   8,  -4,   0, INF, INF, INF },
            { INF,  10, INF,  11,   0,   9, INF },
            { INF, INF,  13, INF,  14,   0, INF },
            { -5,  15, INF,  -6, INF,  16,   0 }
        };
        }
    }

    Matrix generateLargeGraph(int n) {
        Matrix W(n, std::vector<int>(n, INF));
        std::mt19937 rng(555);
        std::uniform_int_distribution<int> edgeChance(1, 100);
        std::uniform_int_distribution<int> weight(1, 40);
        for (int i = 0; i < n; ++i) {
            W[i][i] = 0;
            for (int j = 0; j < n; ++j) {
                if (i != j && edgeChance(rng) <= 35) {
                    W[i][j] = weight(rng);
                }
            }
        }
        return W;
    }

    void prepareMatrices(const Matrix& W, Matrix& D, Matrix& Next) {
        int n = static_cast<int>(W.size());
        D = W;
        Next.assign(n, std::vector<int>(n, -1));
        for (int i = 0; i < n; ++i) {
            for (int j = 0; j < n; ++j) {
                if (i == j) Next[i][j] = i;
                else if (D[i][j] < INF / 2) Next[i][j] = j;
            }
        }
    }

    RunStats solveSequential(const Matrix& W) {
        int n = static_cast<int>(W.size());
        RunStats res;
        prepareMatrices(W, res.dist, res.next);
        res.perThreadMs.resize(1, 0.0);

        double t0 = omp_get_wtime();
        for (int k = 0; k < n; ++k) {
            for (int i = 0; i < n; ++i) {
                if (res.dist[i][k] >= INF / 2) continue;
                for (int j = 0; j < n; ++j) {
                    if (res.dist[k][j] < INF / 2 && res.dist[i][k] + res.dist[k][j] < res.dist[i][j]) {
                        res.dist[i][j] = res.dist[i][k] + res.dist[k][j];
                        res.next[i][j] = res.next[i][k];
                    }
                }
            }
        }
        res.totalMs = (omp_get_wtime() - t0) * 1000.0;
        res.perThreadMs[0] = res.totalMs;

        for (int i = 0; i < n; ++i) {
            if (res.dist[i][i] < 0) res.hasNegativeCycle = true;
        }
        return res;
    }

    RunStats solveParallel(const Matrix& W, int threads) {
        int n = static_cast<int>(W.size());
        RunStats res;
        prepareMatrices(W, res.dist, res.next);
        res.perThreadMs.assign(threads, 0.0);

        omp_set_dynamic(0);
        double globalStart = omp_get_wtime();

#pragma omp parallel num_threads(threads)
        {
            int tid = omp_get_thread_num();
            double localStart = omp_get_wtime();

            for (int k = 0; k < n; ++k) {
#pragma omp for schedule(static)
                for (int i = 0; i < n; ++i) {
                    if (res.dist[i][k] >= INF / 2) continue;
                    for (int j = 0; j < n; ++j) {
                        if (res.dist[k][j] < INF / 2 && res.dist[i][k] + res.dist[k][j] < res.dist[i][j]) {
                            res.dist[i][j] = res.dist[i][k] + res.dist[k][j];
                            res.next[i][j] = res.next[i][k];
                        }
                    }
                }
            }
            res.perThreadMs[tid] = (omp_get_wtime() - localStart) * 1000.0;
        }

        res.totalMs = (omp_get_wtime() - globalStart) * 1000.0;
        for (int i = 0; i < n; ++i) {
            if (res.dist[i][i] < 0) res.hasNegativeCycle = true;
        }
        return res;
    }

    void printDistMatrix(const Matrix& M) {
        int n = static_cast<int>(M.size());
        std::cout << "     ";
        for (int j = 0; j < n; ++j) std::cout << std::setw(6) << ("[" + std::to_string(j + 1) + "]");
        std::cout << "\n";
        for (int i = 0; i < n; ++i) {
            std::cout << std::setw(4) << ("[" + std::to_string(i + 1) + "]") << " ";
            for (int j = 0; j < n; ++j) {
                if (M[i][j] >= INF / 2) std::cout << std::setw(6) << "INF";
                else std::cout << std::setw(6) << M[i][j];
            }
            std::cout << "\n";
        }
    }

    void printPathMatrix(const Matrix& Next) {
        int n = static_cast<int>(Next.size());
        std::cout << "     ";
        for (int j = 0; j < n; ++j) std::cout << std::setw(6) << ("[" + std::to_string(j + 1) + "]");
        std::cout << "\n";
        for (int i = 0; i < n; ++i) {
            std::cout << std::setw(4) << ("[" + std::to_string(i + 1) + "]") << " ";
            for (int j = 0; j < n; ++j) {
                if (Next[i][j] == -1) std::cout << std::setw(6) << "-";
                else std::cout << std::setw(6) << (Next[i][j] + 1);
            }
            std::cout << "\n";
        }
    }

    void querySinglePair(const RunStats& stats) {
        int n = static_cast<int>(stats.dist.size());
        int u = Utils::getValidInt("Початкова вершина u (1.." + std::to_string(n) + "): ", 1, n) - 1;
        int v = Utils::getValidInt("Кінцева вершина v (1.." + std::to_string(n) + "): ", 1, n) - 1;

        if (stats.hasNegativeCycle) {
            std::cout << "[Примітка] У графі є від'ємний цикл — найкоротший шлях може не існувати.\n";
        }
        if (stats.dist[u][v] >= INF / 2 || stats.next[u][v] == -1) {
            std::cout << "Шляху з вершини " << (u + 1) << " у вершину " << (v + 1) << " не існує.\n";
            return;
        }

        std::vector<int> route = { u };
        std::vector<bool> used(n, false);
        used[u] = true;
        int cur = u;

        while (cur != v) {
            cur = stats.next[cur][v];
            if (cur == -1 || used[cur]) break;
            used[cur] = true;
            route.push_back(cur);
        }

        std::cout << "Результат (" << (u + 1) << " -> " << (v + 1) << "): ";
        std::cout << "Мінімальна відстань = " << stats.dist[u][v] << " | Маршрут: ";
        for (size_t i = 0; i < route.size(); ++i) {
            std::cout << (route[i] + 1) << (i + 1 < route.size() ? " -> " : "");
        }
        std::cout << "\n";
    }

    Matrix readCustomMatrix() {
        int n = Utils::getValidInt("Введіть кількість вершин графа (2..50): ", 2, 50);
        Matrix W(n, std::vector<int>(n, INF));
        std::cout << "Введіть матрицю відстаней (через пробіл; для нескінченності пишіть INF або 00):\n";

        for (int i = 0; i < n; ++i) {
            while (true) {
                std::cout << "Рядок " << (i + 1) << ": ";
                std::string line, tok;
                std::getline(std::cin, line);
                std::istringstream iss(line);
                std::vector<std::string> items;
                while (iss >> tok) items.push_back(tok);

                if (static_cast<int>(items.size()) != n) {
                    std::cout << "[Помилка] Потрібно ввести рівно " << n << " елементів.\n";
                    continue;
                }

                bool valid = true;
                for (int j = 0; j < n; ++j) {
                    std::string low = items[j];
                    std::transform(low.begin(), low.end(), low.begin(), ::tolower);
                    if (low == "inf" || items[j] == "00") {
                        W[i][j] = INF;
                    }
                    else {
                        try {
                            size_t pos = 0;
                            int val = std::stoi(items[j], &pos);
                            if (pos != items[j].size()) throw 0;
                            W[i][j] = val;
                        }
                        catch (...) {
                            std::cout << "[Помилка] Неправильне значення '" << items[j] << "'. Повторіть рядок.\n";
                            valid = false;
                            break;
                        }
                    }
                }
                if (valid) break;
            }
        }
        return W;
    }

    void processGraph(const Matrix& W, const std::string& label, int th1, int th2) {
        int n = static_cast<int>(W.size());
        std::cout << "\n";
        Utils::printDivider('=');
        std::cout << " ЗАВДАННЯ 2 | ФЛОЙД-УОРШЕЛЛ | " << label << " (N = " << n << ")\n";
        Utils::printDivider('=');

        if (n <= 15) {
            std::cout << "\nВхідна матриця відстаней W:\n";
            printDistMatrix(W);
        }

        RunStats seq = solveSequential(W);
        RunStats par1 = solveParallel(W, th1);
        RunStats par2 = solveParallel(W, th2);

        // Якщо є цикл від'ємної ваги, перевіряємо узгодженість його виявлення
        bool ok1 = seq.hasNegativeCycle ? par1.hasNegativeCycle : (seq.dist == par1.dist);
        bool ok2 = seq.hasNegativeCycle ? par2.hasNegativeCycle : (seq.dist == par2.dist);

        std::cout << std::fixed << std::setprecision(4);
        std::cout << "\n--- ВИМІРЮВАННЯ ПРОДУКТИВНОСТІ ---\n";
        std::cout << "1. Послідовна версія (основний потік): " << seq.totalMs << " мс (1.00x)\n\n";

        std::cout << "2. Паралельна версія (" << th1 << " потоки):       " << par1.totalMs << " мс "
            << "(Прискорення: " << std::setprecision(2) << (par1.totalMs > 0 ? seq.totalMs / par1.totalMs : 0.0)
            << "x | Статус: " << (ok1 ? "OK" : "ERR") << ")\n" << std::setprecision(4);
        for (int t = 0; t < th1; ++t) {
            std::cout << "   * Потік #" << t << ": " << par1.perThreadMs[t] << " мс\n";
        }

        std::cout << "\n3. Паралельна версія (" << th2 << " потоків):      " << par2.totalMs << " мс "
            << "(Прискорення: " << std::setprecision(2) << (par2.totalMs > 0 ? seq.totalMs / par2.totalMs : 0.0)
            << "x | Статус: " << (ok2 ? "OK" : "ERR") << ")\n" << std::setprecision(4);
        for (int t = 0; t < th2; ++t) {
            std::cout << "   * Потік #" << t << ": " << par2.perThreadMs[t] << " мс\n";
        }

        if (seq.hasNegativeCycle) {
            std::cout << "\n[УВАГА] У графі виявлено цикл від'ємної ваги (D[i][i] < 0)!\n";
        }

        while (true) {
            std::cout << "\n1. Вивести матрицю мінімальних відстаней (D) та матрицю шляхів (Next)\n";
            std::cout << "2. Знайти найкоротший шлях для конкретної пари вершин (u -> v)\n";
            std::cout << "0. Назад\n";
            int sub = Utils::getValidInt("Ваш вибір: ", 0, 2);
            if (sub == 0) break;
            if (sub == 1) {
                if (n > 20) {
                    std::cout << "Матриця розміром " << n << "x" << n << " занадто велика для виведення в консоль.\n";
                }
                else {
                    std::cout << "\n[Матриця мінімальних відстаней D]:\n";
                    printDistMatrix(seq.dist);
                    std::cout << "\n[Матриця найкоротших шляхів Next]:\n";
                    printPathMatrix(seq.next);
                }
            }
            else {
                querySinglePair(seq);
            }
        }
    }

    void menu(int th1, int th2) {
        while (true) {
            std::cout << "\n--- МЕНЮ ЗАВДАННЯ 2 (Алгоритм Флойда-Уоршелла) ---\n";
            std::cout << "1. Тест 5 (Додаток 2 — основний тест для 5-го варіанта)\n";
            std::cout << "2. Інші тести з Додатку 2 (Тести 1..5)\n";
            std::cout << "3. Ввести власну матрицю відстаней\n";
            std::cout << "4. Бенчмарк масштабованості на великому графі (N = 400 вершин)\n";
            std::cout << "0. Повернутися до головного меню\n";
            int cmd = Utils::getValidInt("Оберіть дію: ", 0, 4);
            if (cmd == 0) break;

            if (cmd == 1) {
                processGraph(getPresetMatrix(5), "Додаток 2: Тест 5", th1, th2);
            }
            else if (cmd == 2) {
                int id = Utils::getValidInt("Введіть номер тесту (1..5): ", 1, 5);
                processGraph(getPresetMatrix(id), "Додаток 2: Тест " + std::to_string(id), th1, th2);
            }
            else if (cmd == 3) {
                Matrix custom = readCustomMatrix();
                processGraph(custom, "Користувацький граф", th1, th2);
            }
            else {
                processGraph(generateLargeGraph(400), "Бенчмарк граф", th1, th2);
            }
        }
    }
}

// ============================================================================
// ТОЧКА ВХОДУ
// ============================================================================
int main() {
#ifdef _WIN32
    SetConsoleCP(1251);
    SetConsoleOutputCP(1251);
#endif

    int threadsVar1 = 4; // Перша варіація потоків
    int threadsVar2 = 8; // Друга варіація потоків

    while (true) {
        std::cout << "\n";
        Utils::printDivider('=');
        std::cout << "  ЛАБОРАТОРНА РОБОТА №3 | ПАРАЛЕЛЬНІ ОБЧИСЛЕННЯ З OPENMP (C++)\n";
        std::cout << "  Варіант №5 | Конфігурації потоків: " << threadsVar1 << " та " << threadsVar2
            << " | Доступно потоків CPU: " << omp_get_max_threads() << "\n";
        Utils::printDivider('=');
        std::cout << "1. Завдання 1: Обчислення суми поліномів (Варіант 5)\n";
        std::cout << "2. Завдання 2: Паралельний алгоритм Флойда-Уоршелла\n";
        std::cout << "3. Змінити кількість потоків для порівняння (зараз "
            << threadsVar1 << " і " << threadsVar2 << ")\n";
        std::cout << "0. Вихід\n";
        Utils::printDivider('-');

        int choice = Utils::getValidInt("Оберіть пункт меню: ", 0, 3);
        if (choice == 0) break;
        if (choice == 1) {
            PolynomialTask::menu(threadsVar1, threadsVar2);
        }
        else if (choice == 2) {
            FloydTask::menu(threadsVar1, threadsVar2);
        }
        else {
            int maxTh = omp_get_max_threads();
            threadsVar1 = Utils::getValidInt("Перша кількість потоків (2.." + std::to_string(maxTh) + "): ", 2, maxTh);
            threadsVar2 = Utils::getValidInt("Друга кількість потоків (2.." + std::to_string(maxTh) + "): ", 2, maxTh);
        }
    }

    return 0;
}

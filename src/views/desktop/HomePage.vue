<template>
    <main-page-layout no-navbar>
        <template #content>
            <overview-dashboard :layout="layout" :loading="loadingOverview" @refresh="reload" />
            <budget-overview-card class="mt-4" :loading="loadingBudget" :budget-summary="budgetSummary" :unbudgeted="unbudgeted" />
        </template>
    </main-page-layout>
</template>

<script setup lang="ts">
import OverviewDashboard from './overview/OverviewDashboard.vue';
import BudgetOverviewCard, { type BudgetSummaryItem, type UnbudgetedItem } from '@/components/desktop/BudgetOverviewCard.vue';

import { ref, computed } from 'vue';
import axios from 'axios';

import { useSettingsStore } from '@/stores/setting.ts';
import { useAccountsStore } from '@/stores/account.ts';
import { useTransactionCategoriesStore } from '@/stores/transactionCategory.ts';
import { useOverviewStore } from '@/stores/overview.ts';
import { useDesktopPageStore } from '@/stores/desktopPage.ts';

import type { PartialRecord } from '@/core/base.ts';
import type { ApiResponse } from '@/core/api.ts';
import { CategoryType } from '@/core/category.ts';
import { type DesktopOverviewLayout, OverviewWidgetDataRequirement } from '@/core/overview_layout.ts';
import { DESKTOP_OVERVIEW_WIDGET_DEFINITIONS, DEFAULT_DESKTOP_OVERVIEW_LAYOUT } from '@/consts/overview_layout.ts';

import services from '@/lib/services.ts';
import { getThisMonthFirstUnixTime, getThisMonthLastUnixTime } from '@/lib/datetime.ts';
import { isUserLogined, isUserUnlocked } from '@/lib/userstate.ts';
import { getShareCacheImageBlob } from '@/lib/cache.ts';
import {
    getOverviewDataRequirements,
    getOverviewTransactionOverviewMonths,
    getOverviewUnreconciledTransactionAccountIds,
    getOverviewRecentTransactionsQueries,
    getOverviewAssetTrendMonths,
    getOverviewCalendarHeatmapMonths,
    getOverviewTransactionCategoryStatisticDateTypes,
    parseDesktopOverviewLayout
} from '@/lib/overview_layout.ts';
import logger from '@/lib/logger.ts';

const settingsStore = useSettingsStore();
const accountsStore = useAccountsStore();
const transactionCategoriesStore = useTransactionCategoriesStore();
const overviewStore = useOverviewStore();
const desktopPageStore = useDesktopPageStore();

const loadingOverview = ref<boolean>(true);
const loadingBudget = ref<boolean>(true);
const budgetSummary = ref<BudgetSummaryItem[]>([]);
const unbudgeted = ref<UnbudgetedItem[]>([]);

interface BudgetTargetRawItem {
    id: string;
    categoryId: string;
    year: number;
    month: number;
    amount: string;
}

interface SavingsActualRawItem {
    categoryId: string;
    transferOut: string;
    transferIn: string;
    net: string;
}

const layout = computed<DesktopOverviewLayout>(() => {
    try {
        return parseDesktopOverviewLayout(settingsStore.appSettings.desktopOverviewPageLayout);
    } catch (error) {
        logger.warn('failed to parse desktop overview page layout, fallback to default layout', error);
        return DEFAULT_DESKTOP_OVERVIEW_LAYOUT;
    }
});

async function loadBudgetOverview(): Promise<void> {
    loadingBudget.value = true;

    try {
        const now = new Date();
        const year = now.getFullYear();
        const month = now.getMonth() + 1;
        const startTime = getThisMonthFirstUnixTime();
        const endTime = getThisMonthLastUnixTime();
        const [budgetResp, statsResp, savingsResp] = await Promise.all([
            axios.get<ApiResponse<BudgetTargetRawItem[]>>(`v1/budget/targets.json?year=${year}&month=${month}`),
            services.getTransactionStatistics({ startTime, endTime, tagFilter: '', keyword: '', matchMode: 0, useTransactionTimezone: false }),
            axios.get<ApiResponse<{ items: SavingsActualRawItem[] }>>(`v1/budget/savings-actuals.json?year=${year}&month=${month}`)
        ]);
        const targets = budgetResp.data?.result ?? [];
        const statsItems = statsResp.data?.result?.items ?? [];
        const savingsItems = savingsResp.data?.result?.items ?? [];

        const spentBySubcategoryId: Record<string, number> = {};
        for (const item of statsItems) {
            const cat = transactionCategoriesStore.allTransactionCategoriesMap[item.categoryId];
            if (cat && cat.type === CategoryType.Expense) {
                spentBySubcategoryId[item.categoryId] = (spentBySubcategoryId[item.categoryId] ?? 0) + Number(item.amount);
            }
        }

        const savingsNetBySubId: Record<string, number> = {};
        for (const item of savingsItems) {
            savingsNetBySubId[item.categoryId] = Number(item.net);
        }

        const budgetedSubcategoryIds = new Set<string>();
        for (const target of targets) {
            budgetedSubcategoryIds.add(target.categoryId);
        }

        const parentGroups: Record<string, { name: string; icon: string; color: string; isSavings: boolean; totalBudgeted: number; totalSpent: number }> = {};
        for (const target of targets) {
            const subCat = transactionCategoriesStore.allTransactionCategoriesMap[target.categoryId];
            if (!subCat || !subCat.parentId || subCat.parentId === '0') continue;
            const parentId = subCat.parentId;
            const parentCat = transactionCategoriesStore.allTransactionCategoriesMap[parentId];
            if (!parentCat) continue;
            const group = parentGroups[parentId] ?? (parentGroups[parentId] = { name: parentCat.name, icon: parentCat.icon, color: parentCat.color, isSavings: parentCat.type === CategoryType.Transfer, totalBudgeted: 0, totalSpent: 0 });
            group.totalBudgeted += Number(target.amount);
        }

        for (const [parentId, group] of Object.entries(parentGroups)) {
            const parentCat = transactionCategoriesStore.allTransactionCategoriesMap[parentId];
            const isTransfer = parentCat?.type === CategoryType.Transfer;
            for (const subCat of parentCat?.subCategories ?? []) {
                group.totalSpent += isTransfer
                    ? (savingsNetBySubId[subCat.id] ?? 0)
                    : (spentBySubcategoryId[subCat.id] ?? 0);
            }
        }

        budgetSummary.value = Object.values(parentGroups).map(g => ({
            categoryName: g.name,
            iconId: g.icon,
            color: g.color,
            budgeted: g.totalBudgeted,
            spent: g.totalSpent,
            remaining: g.totalBudgeted - g.totalSpent,
            isSavings: g.isSavings,
        }));

        const unbudgetedList: UnbudgetedItem[] = [];
        for (const [subcatId, spent] of Object.entries(spentBySubcategoryId)) {
            if (spent <= 0 || budgetedSubcategoryIds.has(subcatId)) continue;
            const subCat = transactionCategoriesStore.allTransactionCategoriesMap[subcatId];
            if (!subCat) continue;
            const parentCat = subCat.parentId && subCat.parentId !== '0'
                ? transactionCategoriesStore.allTransactionCategoriesMap[subCat.parentId]
                : undefined;
            const categoryName = parentCat ? `${parentCat.name} > ${subCat.name}` : subCat.name;
            const iconSource = parentCat ?? subCat;
            unbudgetedList.push({ categoryName, iconId: iconSource.icon, color: iconSource.color, spent });
        }
        unbudgeted.value = unbudgetedList;
    } catch (error) {
        logger.warn('failed to load budget overview', error);
    } finally {
        loadingBudget.value = false;
    }
}

function clearShareImageCache(): void {
    getShareCacheImageBlob().then(blob => {
        if (blob) {
            logger.warn('desktop version does not support receving shared image, the share image cache has been cleared');
        }
    });
}

function reload(force: boolean): void {
    loadingOverview.value = true;

    const requirements: PartialRecord<OverviewWidgetDataRequirement, boolean> = getOverviewDataRequirements(layout.value, DESKTOP_OVERVIEW_WIDGET_DEFINITIONS);
    const promises: Promise<unknown>[] = [
        accountsStore.loadAllAccounts({ force: false }),
        transactionCategoriesStore.loadAllCategories({ force: false }).then(() => loadBudgetOverview())
    ];

    if (requirements[OverviewWidgetDataRequirement.TransactionOverview]) {
        promises.push(overviewStore.loadTransactionOverview({
            force: force,
            months: getOverviewTransactionOverviewMonths(layout.value)
        }));
    }

    if (requirements[OverviewWidgetDataRequirement.AccountUnreconciledTransactionCounts]) {
        promises.push(overviewStore.loadTransactionUnreconciledCounts({
            force: force,
            accountIds: getOverviewUnreconciledTransactionAccountIds(layout.value)
        }));
    }

    if (requirements[OverviewWidgetDataRequirement.TransactionCategoryStatistics]) {
        for (const dateType of getOverviewTransactionCategoryStatisticDateTypes(layout.value)) {
            promises.push(overviewStore.loadTransactionCategoryStatistics({
                force: force,
                dateType: dateType
            }));
        }
    }

    if (requirements[OverviewWidgetDataRequirement.AssetTrends]) {
        promises.push(overviewStore.loadTransactionAssetTrends({
            force: force,
            months: getOverviewAssetTrendMonths(layout.value)
        }));
    }

    if (requirements[OverviewWidgetDataRequirement.RecentTransactions]) {
        promises.push(overviewStore.loadRecentTransactions({
            force: force,
            queries: getOverviewRecentTransactionsQueries(layout.value)
        }));
    }

    if (requirements[OverviewWidgetDataRequirement.CurrentMonthTransactions]) {
        promises.push(overviewStore.loadCurrentMonthTransactions({
            force: force
        }));
    }

    if (requirements[OverviewWidgetDataRequirement.DailyTransactionAmounts]) {
        promises.push(overviewStore.loadTransactionDailyAmounts({
            force: force,
            months: getOverviewCalendarHeatmapMonths(layout.value)
        }));
    }

    if (requirements[OverviewWidgetDataRequirement.CurrentMonthScheduledTransactions]) {
        promises.push(overviewStore.loadCurrentMonthScheduledTransactions());
    }

    Promise.all(promises).then(() => {
        loadingOverview.value = false;

        if (force) {
            desktopPageStore.addToast('Data has been updated');
        }
    }).catch(error => {
        loadingOverview.value = false;

        if (!error.processed) {
            desktopPageStore.addErrorToast(error);
        }
    });
}

clearShareImageCache();

if (isUserLogined() && isUserUnlocked()) {
    reload(false);
}
</script>

<style>
.overview-card-background {
    position: absolute;
    inline-size: 9rem;
    inset-block-end: 0;
    inset-inline-end: 0;
}

.overview-card-background-image {
    position: absolute;
    inline-size: 5rem;
    inset-block-end: 0.5rem;
    inset-inline-end: 1rem;
}
</style>

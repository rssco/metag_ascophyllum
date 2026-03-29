# 1. Table
```r
abundance <- read.table("01_Tables/13_abundance_242mags.txt", sep="\t", dec=".", header=TRUE)
colnames(abundance)[1] <- "bins"
mag <- read.table("01_Tables/02_MAG_quality_CHECKM_GTDB.csv", sep=",", dec=".", header=TRUE)
sample <- read.table("01_Tables/15_samples.csv", sep=",", dec=".", header=TRUE)
```

# 2. Heatmap 
## Test stats 
```r
# Transformation des données en format long
modules_long <- abundance %>%
  pivot_longer(
    cols = starts_with(c("JAN", "APR", "JUL", "SEP")),
    names_to = "Seasons_Measure",
    values_to = "Coverage"
  ) %>%
  mutate(
    Seasons = case_when(
      grepl("JAN", Seasons_Measure) ~ "Winter",
      grepl("APR", Seasons_Measure) ~ "Spring",
      grepl("JUL", Seasons_Measure) ~ "Summer",
      grepl("SEP", Seasons_Measure) ~ "Autumn"
    ),
    Seasons = factor(Seasons, levels = c("Winter", "Spring", "Summer", "Autumn")) # Conversion explicite
  )

# Initialisation pour stocker les résultats
results <- data.frame(bins = character(), Pvalue = numeric(), stringsAsFactors = FALSE)

# Boucle pour effectuer ANOVA ou Kruskal-Wallis par module
for (bins in unique(modules_long$bins)) {
  subset <- modules_long %>% filter(bins == !!bins)
  
  # Vérification des hypothèses
  normality <- subset %>%
    group_by(Seasons) %>%
    summarise(
      n = n(),
      unique_values = length(unique(Coverage)),
      p_value = ifelse(n >= 3 & unique_values > 1, shapiro.test(Coverage)$p.value, NA), # Vérifie la variabilité
      .groups = "drop"
    ) %>%
    summarise(normal = all(p_value > 0.05, na.rm = TRUE)) %>%
    pull(normal)
  
  homogeneity <- leveneTest(Coverage ~ Seasons, data = subset)$"Pr(>F)"[1] > 0.05
  
  if (!is.na(normality) && normality && homogeneity) {
    # ANOVA
    model <- aov(Coverage ~ Seasons, data = subset)
    p_value <- summary(model)[[1]][["Pr(>F)"]][1]
  } else {
    # Test de Kruskal-Wallis
    p_value <- kruskal.test(Coverage ~ Seasons, data = subset)$p.value
  }
  
  # Stockage des résultats
  results <- rbind(results, data.frame(bins = bins, Pvalue = p_value))
}

# Correction pour tests multiples
results$Adjusted_Pvalue <- p.adjust(results$Pvalue, method = "fdr")

# Modules significatifs
significant_mags <- results %>% filter(Adjusted_Pvalue < 0.05)

# Affichage des modules significatifs
print(significant_mags)
```

```r
mag %<>% dplyr::select(MAG, gtdb_taxonomy) %>% separate(gtdb_taxonomy, c("Kingdom", "Phylum", "Class", "Order", "Family", "Genus", "Species"), sep=";") 
colnames(mag)[1] <- "bins"

mag2 <- merge(mag, abundance, by="bins")
merged <- merge(significant_mags, mag2, by="bins")

#write.table(merged, "01_Tables/16_mag_signif_seasons.tsv", sep="\t", quote = FALSE, row.names = FALSE)
```


## Plot
```r
signif <- read.table("01_Tables/16_mag_signif_seasons.tsv", sep="\t", dec=".", header=TRUE, row.names = 1)
signif %<>% select(APR_1:SEP_4)
signif %<>% t()
cor_matrix <- cor(signif, method = "pearson", use = "pairwise.complete.obs")
dist_matrix <- as.dist(1 - cor_matrix)
hc <- hclust(dist_matrix, method = "average")
mag_order <- rownames(cor_matrix)[hc$order]

signif <- read.table("01_Tables/16_mag_signif_seasons.tsv", sep="\t", dec=".", header=TRUE, row.names = 1)
signif$MAG <- rownames(signif)
signif <- pivot_longer(signif, c(7:22))
colnames(signif)[7] <- "MAG_name"
colnames(signif)[8] <- "sample_id"
colnames(signif)[9] <- "Abundance"

sample <- read.table("01_Tables/15_samples.csv", sep=",", dec=".", header=TRUE)
colnames(sample)[1] <- "sample_id"
signif <- left_join(signif, sample, by ="sample_id")


signif$Month <- factor(signif$Month, levels = c("January", "April", "July", "September"))
signif$MAG_name <- factor(signif$MAG_name, levels=mag_order)
signif$sample_id <- factor(signif$sample_id, levels = c(
                                                            "JAN_2","JAN_3","JAN_4","JAN_5",
                                                            "APR_1","APR_2","APR_3","APR_4",
                                                            "JUL_1","JUL_2","JUL_3","JUL_5",
                                                            "SEP_1","SEP_2","SEP_3","SEP_4"))

colors1 <- brewer.pal(11, "RdYlBu")


palette_class <- c("Planctomycetia"="#645A9F",
                   "UBA1135"="#5CA8C4",
                   "Cyanobacteriia"="#00441B",
                   "UBA2361"="#F9B7F3",
                   "Bacteroidia"="#67223F",
                   "Gammaproteobacteria"="#B03F00",
                   "Alphaproteobacteria"="#08306B",
                   "UBA9160"="#C2F6F9" )

a <- ggplot(signif, aes(x=sample_id,y=MAG_name,fill=Abundance)) + geom_tile() + 
  facet_nested(.~Month,space = "free", scales = "free")+
  scale_fill_gradientn(colours =rev(colors1),name="Abundance", trans='pseudo_log') +
  theme_bw()+
  theme(axis.text.x = element_text(size=8, angle=90,hjust=0.95,vjust=0.5, color="black"), 
        axis.text.y = element_text(size=8, color="black"), 
        panel.background = element_blank(), 
        legend.title = element_text(size=9, face = "bold", color="black"),
         strip.text.y = element_text(size=9,angle = 0, face = "bold.italic"),
        panel.spacing.x  = unit(0.1, "lines"),
        panel.spacing.y  = unit(0.05, "lines")) +
  xlab(NULL) + ylab(NULL) #+ pdf("02_Figures/01_mag_signif_seasons.pdf", width = 10, height = 5)


b <- ggplot(signif, aes(x = 1, y = MAG_name)) + geom_tile(aes(fill=Class)) +
  theme(axis.text.y = element_blank(), axis.title.y = element_blank(),
        axis.text.x = element_blank(), axis.title.x = element_blank(),
        axis.ticks = element_blank(), strip.background = element_blank(), strip.text = element_blank(),
        legend.title = element_text(size = 10, face = "bold"), legend.text = element_text(size = 10),
        panel.grid.major = element_blank(), panel.grid.minor = element_blank(),
        panel.border = element_blank()) + scale_fill_manual(values = palette_class)

genus_unique <- signif[!duplicated(signif$MAG_name), ]

c <- ggplot(genus_unique, aes(x = 1, y = MAG_name, label = Genus)) +
  geom_text(size = 3, hjust = 0, fontface = "italic") + 
  theme_void()+
  theme(panel.background = element_blank(),  plot.background  = element_blank()  )

 a %>% insert_right(b, width = 0.05) %>%  insert_right(c, width = 0.4)
 ggsave("02_Figures/13_mag_signif_seasons.pdf", height = 5, width = 12)
```

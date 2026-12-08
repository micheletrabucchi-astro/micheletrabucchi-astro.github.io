<script setup>
  import Widget from './Widget.vue';
</script>
<!-- ####################################################################### -->
<template>
  <div class="widgets-block">
    <Widget iconPath="/icons/envelope-solid.svg"
            url="mailto:michele.trabucchi@unipd.it"
            altText="contact me"/>
    <Widget iconPath="/icons/orcid.svg"
            url="https://orcid.org/0000-0002-1429-2388"
            altText="My profile on ORCID"/>
    <Widget iconPath="/icons/ads.svg"
            url="https://scixplorer.org/search?ads_compat=1&fq=%7B%21type%3Daqp+v%3D%24fq_database%7D&fq_database=%28database%3Aastronomy+OR+database%3Aphysics%29&fromADS=True&p=1&q=%28author%3A%22trabucchi%2C+m%22+OR+orcid%3A0000-0002-1429-2388%29+collection%3Aastronomy+&sort=date+desc&d=astrophysics"
            altText="My publications on SciX by NASA/ADS"/>
    <Widget iconPath="/icons/arxiv.svg"
            url="https://arxiv.org/search/advanced?advanced=1&terms-0-operator=AND&terms-0-term=0000-0002-1429-2388&terms-0-field=orcid&classification-physics_archives=all&classification-include_cross_list=include&date-filter_by=all_dates&date-year=&date-from_date=&date-to_date=&date-date_type=submitted_date&abstracts=show&size=50&order=-announced_date_first"
            altText="My papers on arXiv"/>
    <Widget iconPath="/icons/google-scholar.svg"
            url="https://scholar.google.com/scholar?hl=it&as_sdt=0%2C5&q=michele+trabucchi+astro&btnG="
            altText="Look me up on Google Scholar"/>
    <Widget iconPath="/icons/researchgate.svg"
            url="https://www.researchgate.net/profile/Michele_Trabucchi2"
            altText="Look me up on ResearchGate"/>
    <Widget iconPath="/icons/scopus.svg"
            url="https://www.scopus.com/authid/detail.uri?authorId=57193167327"
            altText="Look me up on Scopus"/>
  </div>
</template>
<!-- ####################################################################### -->
<style scoped>
  .widgets-block {
    padding: 30px 0 0 0;
    display: flex;
    flex-direction: row;
    justify-content: center;
    align-items: center;
  }
  @media (max-width: 1279px) {
    .widgets-block {
      width: 100%;
      flex-wrap: wrap;
      padding-top: 16px;
    }
  }
</style>